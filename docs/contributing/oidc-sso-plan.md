# OIDC/SSO-implementatieplan voor Baby Buddy

**Status:** concept — alleen bedoeld voor uitwerking en review op de fork
`Daltonganger/babybuddy`. Nog niet bedoeld als upstream PR naar
`babybuddy/babybuddy`.

**Basis:** `master` van `Daltonganger/babybuddy`, gelijkgetrokken met
`babybuddy/babybuddy` op commit `6381dcef` (16 december 2026, 61 commits na
release `v2.11.0`).

---

## 1. Samenvatting

**Doel:** optionele OIDC-login toevoegen aan Baby Buddy, zodat gebruikers via
Authelia (of een andere OIDC-provider) kunnen inloggen, naast de bestaande
lokale login en API-token-authenticatie.

**Belangrijkste uitgangspunten:**

- OIDC staat **standaard uit** (`OIDC_ENABLED=False`).
- Bestaande functionaliteit blijft ongewijzigd:
  - lokale Django-login
  - DRF TokenAuthentication voor de API
  - `REVERSE_PROXY_AUTH` / `CustomRemoteUser`
  - `django-axes` lockout
  - access expiry
  - caregiver/read-only rollen
- Nieuwe OIDC-gebruikers krijgen **standaard geen rechten**; rollen worden in
  Baby Buddy toegewezen of optioneel via Authelia-groepen gemapt.
- De uiteindelijke upstream PR zou worden gemaakt vanaf `upstream/master` in de
  fork `Daltonganger/babybuddy`, met een PR tegen
  `babybuddy/babybuddy:master`.

**Gekozen library:** `mozilla-django-oidc`.

Waarom niet `django-allauth`?

- `django-allauth` is zwaarder: eigen templates, middleware, migrations,
  accountflows en veel providers.
- Upstream PR #973 gebruikt `django-allauth`, maar is stale/conflicterend sinds
  april 2025.
- Voor een eerste, reviewbare OIDC-PR is `mozilla-django-oidc` gerichter en
  minder invasief.
- Als maintainers liever `django-allauth` willen, kan dat als alternatief worden
  besproken; dan wordt de PR-opzet anders.

---

## 2. Scope

### In scope

- OIDC authorization-code flow met Authelia.
- Optionele login-knop op de loginpagina.
- Gebruikersaanmaak en koppeling op basis van OIDC `issuer` + `subject`.
- Claim-mapping:
  - `preferred_username` → Django username
  - `email` → e-mail
  - `name` / `given_name` / `family_name` → voor- en achternaam
  - optioneel `groups` → Baby Buddy-rollen
- Optionele logout-redirect naar Authelia.
- Documentatie met Authelia-configuratievoorbeeld.
- Tests voor alle auth-paden.

### Niet in scope (eerste PR)

- Meerdere OIDC-providers tegelijk.
- Volledige vervanging van lokale login.
- OIDC voor de REST API (API blijft token-auth gebruiken).
- Automatische koppeling van bestaande lokale accounts op basis van e-mail of
  username.
- SAML, LDAP of OAuth2 zonder OIDC.
- Wijzigingen aan `REVERSE_PROXY_AUTH`.

---

## 3. Ontwerp

### 3.1 Loginflow

1. Gebruiker opent `/login/`.
2. Als `OIDC_ENABLED=True`, toont de loginpagina een knop
   **“Sign in with Authelia”** (of configureerbare providernaam).
3. Klik → `/oidc/authenticate/` → redirect naar Authelia.
4. Authelia authenticeert en redirect terug naar `/oidc/callback/`.
5. Baby Buddy valideert:
   - state
   - nonce
   - ID-token-signatuur via JWKS
   - issuer/audience/expiry
6. Baby Buddy zoekt een `OIDCIdentity` op basis van `(issuer, subject)`.
7. Bestaat die niet:
   - als `OIDC_CREATE_USER=True`: nieuwe Django-user aanmaken met onbruikbaar
     wachtwoord;
   - anders: login weigeren.
8. Bestaat die wel: user bijwerken en inloggen met een normale Django-sessie.
9. Redirect naar `LOGIN_REDIRECT_URL` (`babybuddy:root-router`).

### 3.2 Identiteitskoppeling: `OIDCIdentity`

Nieuw model in `babybuddy/models.py`:

```python
class OIDCIdentity(models.Model):
    user = models.OneToOneField(
        settings.AUTH_USER_MODEL,
        on_delete=models.CASCADE,
        related_name="oidc_identity",
    )
    issuer = models.CharField(max_length=255)
    subject = models.CharField(max_length=255)
    created = models.DateTimeField(auto_now_add=True)
    last_login = models.DateTimeField(null=True, blank=True)

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["issuer", "subject"],
                name="unique_oidc_identity",
            )
        ]
```

Waarom een apart model?

- `sub` is de enige stabiele identifier bij een OIDC-provider.
- `preferred_username` en `email` kunnen wijzigen of hergebruikt worden.
- Voorkomt account-overname als een username of e-mailadres later aan iemand
  anders wordt toegewezen.
- Maakt later meerdere providers mogelijk zonder het User-model te vervuilen.

Migratie: `babybuddy/migrations/0037_oidcidentity.py`.

### 3.3 Gebruikersaanmaak

Bij eerste login:

- `username`: afgeleid van `preferred_username`, gesanitiseerd volgens Django’s
  username-validator.
- Bij conflict: suffix toevoegen (`-2`, `-3`, …) of een korte hash van `sub`.
- Fallback als `preferred_username` ontbreekt: e-mail lokaal deel, anders
  `oidc-<sub>`.
- `email`, `first_name`, `last_name` uit claims.
- `set_unusable_password()` — geen lokaal wachtwoord.
- `is_active=True`.
- `is_staff=False`, `is_superuser=False`.
- Geen groepen/permissies tenzij groepsmapping is geconfigureerd.

**Belangrijk:** bestaande lokale accounts worden **niet** automatisch gekoppeld op
basis van e-mail of username. Dat zou een account-overname-risico zijn. Koppelen
gebeurt alleen via een bestaande `OIDCIdentity`, of eventueel later via een
expliciete admin-actie.

### 3.4 Rollen en groepen

Twee opties; ik zou de eerste als default nemen en de tweede optioneel toevoegen.

**Default: geen automatische roltoewijzing**

- Nieuwe OIDC-user kan inloggen maar heeft geen rechten.
- Een beheerder wijst in Baby Buddy de rol toe (standaard, read-only, caregiver,
  staff).
- Veiligste default; geen verrassingen bij nieuwe Authelia-gebruikers.

**Optionele groepsmapping via env-vars**

Bijvoorbeeld:

```env
OIDC_GROUP_CLAIM=groups
OIDC_STAFF_GROUPS=babybuddy-staff
OIDC_SUPERUSER_GROUPS=babybuddy-admins
OIDC_CAREGIVER_GROUPS=babybuddy-caregivers
OIDC_READ_ONLY_GROUPS=babybuddy-readonly
```

Gedrag bij elke login:

- Als gebruiker in `OIDC_STAFF_GROUPS` zit → `is_staff=True`, anders `False`.
- Als gebruiker in `OIDC_SUPERUSER_GROUPS` zit → `is_superuser=True`, anders
  `False`.
- Caregiver/read-only group membership wordt gesynchroniseerd.
- Handmatige extra permissies blijven behouden, maar de rollen die door OIDC
  worden beheerd worden overschreven.
- Als geen group-mapping is geconfigureerd, wordt niets aangeraakt.

Dit is een expliciet aandachtspunt voor de PR-review: synchroniseren kan gewenst
zijn, maar moet duidelijk gedocumenteerd worden.

### 3.5 Samenwerking met bestaande auth

- **Lokale login:** blijft werken. Optioneel `OIDC_DISABLE_LOCAL_LOGIN=True` om
  het lokale formulier en wachtwoord-reset te verbergen en `/login/` direct naar
  OIDC te laten redirecten.
- **API:** blijft `TokenAuthentication` + `SessionAuthentication`. OIDC raakt
  `/api/` niet.
- **Reverse proxy auth:** blijft ongewijzigd. Als zowel `REVERSE_PROXY_AUTH` als
  OIDC aan staan, moet gedocumenteerd worden dat de proxy-header voorrang heeft
  / dat je ze beter niet combineert.
- **Axes:** lokale login blijft door Axes beschermd. OIDC-callbacks vallen niet
  onder wachtwoord-lockout; wel moet de callback foutafhandeling veilig zijn.
- **Access expiry:** blijft werken via bestaande middleware en
  `api.authentication.TokenAuthentication`.

### 3.6 Logout

- Standaard: lokale Django-logout via bestaande POST `/logout/`.
- Optioneel: als `OIDC_OP_LOGOUT_ENDPOINT` is ingesteld, na lokale logout
  redirecten naar Authelia’s `end_session_endpoint` met
  `post_logout_redirect_uri`.
- Geen `id_token_hint` tenzij ID-token veilig in de sessie wordt bewaard; anders
  alleen `client_id` + redirect-URI gebruiken.
- Documenteren dat een lokale logout niet automatisch de Authelia-sessie
  beëindigt als de optionele redirect niet is ingesteld.

### 3.7 Beveiliging

- Alleen HTTPS voor OIDC-endpoints in productie.
- `OIDC_VERIFY_SSL=True` als default; `False` alleen voor lokale ontwikkeling.
- `RS256` als signing algorithm.
- Nonce en state validatie.
- PKCE aanzetten als de gekozen libraryversie en Authelia dit ondersteunen.
- Geen client secret in logs, templates of foutmeldingen.
- Geen automatische accountkoppeling op e-mail/username.
- `sub` verplicht aanwezig; login weigeren als `sub` ontbreekt.
- `is_active=False` of verlopen access → login weigeren.
- Redirect-URI exact laten matchen met Authelia-configuratie.
- `ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS`, `SECURE_PROXY_SSL_HEADER` correct
  instellen bij reverse proxy.

---

## 4. Configuratie

### 4.1 Nieuwe environment variables

| Variabele | Default | Verplicht bij OIDC | Toelichting |
|---|---|---|---|
| `OIDC_ENABLED` | `False` | ja | Schakelt OIDC in |
| `OIDC_PROVIDER_NAME` | `Authelia` | nee | Naam op de login-knop |
| `OIDC_OP_AUTHORIZATION_ENDPOINT` | — | ja | Uit discovery-document |
| `OIDC_OP_TOKEN_ENDPOINT` | — | ja | Uit discovery-document |
| `OIDC_OP_USER_ENDPOINT` | — | ja | Uit discovery-document |
| `OIDC_OP_JWKS_ENDPOINT` | — | ja | Uit discovery-document |
| `OIDC_RP_CLIENT_ID` | — | ja | Client ID in Authelia |
| `OIDC_RP_CLIENT_SECRET` | — | ja | Client secret in Authelia |
| `OIDC_RP_SIGN_ALGO` | `RS256` | nee | Algoritme |
| `OIDC_RP_SCOPES` | `openid profile email` | nee | Voeg `groups` toe voor rol-mapping |
| `OIDC_CREATE_USER` | `True` | nee | Onbekende OIDC-users aanmaken |
| `OIDC_VERIFY_SSL` | `True` | nee | TLS-verificatie |
| `OIDC_DISABLE_LOCAL_LOGIN` | `False` | nee | Lokale login verbergen |
| `OIDC_OP_LOGOUT_ENDPOINT` | leeg | nee | Authelia end-session endpoint |
| `OIDC_GROUP_CLAIM` | `groups` | nee | Claim voor groepen |
| `OIDC_STAFF_GROUPS` | leeg | nee | Komma-gescheiden |
| `OIDC_SUPERUSER_GROUPS` | leeg | nee | Komma-gescheiden |
| `OIDC_CAREGIVER_GROUPS` | leeg | nee | Komma-gescheiden |
| `OIDC_READ_ONLY_GROUPS` | leeg | nee | Komma-gescheiden |

Bij `OIDC_ENABLED=True` moeten ontbrekende verplichte variabelen bij startup een
duidelijke `ImproperlyConfigured` geven.

### 4.2 Authelia-clientvoorbeeld

Let op: exacte Authelia-syntax verschilt per versie; dit is een voorbeeld om te
verifiëren tegen de gebruikte Authelia-versie.

```yaml
identity_providers:
  oidc:
    clients:
      - client_id: babybuddy
        client_name: Baby Buddy
        client_secret: '<sterk-geheim>'
        public: false
        authorization_policy: two_factor
        redirect_uris:
          - https://babybuddy.example.com/oidc/callback/
        scopes:
          - openid
          - profile
          - email
          - groups
        response_types:
          - code
        grant_types:
          - authorization_code
        token_endpoint_auth_method: client_secret_basic
```

### 4.3 Baby Buddy env-voorbeeld

```env
OIDC_ENABLED=True
OIDC_PROVIDER_NAME=Authelia
OIDC_OP_AUTHORIZATION_ENDPOINT=https://auth.example.com/api/oidc/authorization
OIDC_OP_TOKEN_ENDPOINT=https://auth.example.com/api/oidc/token
OIDC_OP_USER_ENDPOINT=https://auth.example.com/api/oidc/userinfo
OIDC_OP_JWKS_ENDPOINT=https://auth.example.com/jwks.json
OIDC_RP_CLIENT_ID=babybuddy
OIDC_RP_CLIENT_SECRET=<sterk-geheim>
OIDC_RP_SIGN_ALGO=RS256
OIDC_RP_SCOPES=openid profile email groups
OIDC_CREATE_USER=True
OIDC_VERIFY_SSL=True
```

De endpoint-URL’s moeten uit
`https://auth.example.com/.well-known/openid-configuration` komen.

---

## 5. Bestanden die de PR zou wijzigen

| Bestand | Wijziging |
|---|---|
| `Pipfile` | `mozilla-django-oidc` toevoegen |
| `requirements.txt` | Bijwerken via `pipenv requirements > requirements.txt` |
| `babybuddy/settings/base.py` | OIDC-instellingen, conditionele `INSTALLED_APPS`, `AUTHENTICATION_BACKENDS`, configuratievalidatie |
| `babybuddy/oidc.py` (nieuw) | OIDC-backend, claim-mapping, username-generatie, groepssync, logout-helper |
| `babybuddy/models.py` | `OIDCIdentity` model |
| `babybuddy/migrations/0037_oidcidentity.py` (nieuw) | Migratie |
| `babybuddy/admin.py` | `OIDCIdentity` zichtbaar maken in admin |
| `babybuddy/urls.py` | Conditioneel `mozilla_django_oidc.urls` includen onder `/oidc/` |
| `babybuddy/views.py` | Optionele OIDC-only loginredirect en logout-redirect |
| `babybuddy/templates/registration/login.html` | SSO-knop, optioneel lokaal formulier verbergen |
| `babybuddy/tests/tests_oidc.py` (nieuw) | Unit- en integratietests |
| `docs/configuration/oidc.md` (nieuw) | Documentatie + Authelia-voorbeeld |
| `mkdocs.yml` | Nieuwe docs-pagina in navigatie |
| `docs/configuration/security.md` | Cross-link en uitleg OIDC vs reverse proxy auth |

Geen wijzigingen aan `openapi-schema.yml`, `static/`, of bestaande
API-endpoints.

---

## 6. Belangrijke code-onderdelen

### 6.1 Settings

In `babybuddy/settings/base.py`:

```python
OIDC_ENABLED = bool(strtobool(os.environ.get("OIDC_ENABLED") or "False"))

if OIDC_ENABLED:
    INSTALLED_APPS.append("mozilla_django_oidc")
    AUTHENTICATION_BACKENDS.append(
        "babybuddy.oidc.BabyBuddyOIDCAuthenticationBackend"
    )

    OIDC_RP_CLIENT_ID = os.environ["OIDC_RP_CLIENT_ID"]
    OIDC_RP_CLIENT_SECRET = os.environ["OIDC_RP_CLIENT_SECRET"]
    OIDC_OP_AUTHORIZATION_ENDPOINT = os.environ["OIDC_OP_AUTHORIZATION_ENDPOINT"]
    OIDC_OP_TOKEN_ENDPOINT = os.environ["OIDC_OP_TOKEN_ENDPOINT"]
    OIDC_OP_USER_ENDPOINT = os.environ["OIDC_OP_USER_ENDPOINT"]
    OIDC_OP_JWKS_ENDPOINT = os.environ["OIDC_OP_JWKS_ENDPOINT"]
    OIDC_RP_SIGN_ALGO = os.environ.get("OIDC_RP_SIGN_ALGO", "RS256")
    OIDC_RP_SCOPES = os.environ.get("OIDC_RP_SCOPES", "openid profile email")
    OIDC_CREATE_USER = bool(strtobool(os.environ.get("OIDC_CREATE_USER") or "True"))
    OIDC_VERIFY_SSL = bool(strtobool(os.environ.get("OIDC_VERIFY_SSL") or "True"))
```

Daarnaast een validatiefunctie die bij ontbrekende verplichte variabelen een
duidelijke fout geeft.

### 6.2 Backend

`babybuddy/oidc.py` bevat een subclass van `OIDCAuthenticationBackend` met:

- `filter_users_by_claims(claims)`:
  - zoekt `OIDCIdentity` op `issuer` + `sub`;
  - geeft alleen de gekoppelde user terug;
  - geen fallback op e-mail/username.
- `create_user(claims)`:
  - maakt user met onbruikbaar wachtwoord;
  - maakt `OIDCIdentity`;
  - past optionele groepsmapping toe.
- `update_user(user, claims)`:
  - werkt e-mail/naam bij;
  - werkt `last_login` bij;
  - synchroniseert optionele rollen.
- `get_username(claims)`:
  - sanitiseert `preferred_username`;
  - fallback naar e-mail of `sub`;
  - voorkomt collisions.
- `verify_claims(claims)`:
  - eist `sub`;
  - weigert ongeldige/onvolledige claims.

### 6.3 URLs

In `babybuddy/urls.py`:

```python
if settings.OIDC_ENABLED:
    urlpatterns += [
        path("oidc/", include("mozilla_django_oidc.urls")),
    ]
```

De exacte URL-namen van `mozilla_django_oidc` worden in de template en tests
gebruikt; die worden tijdens implementatie geverifieerd tegen de gekozen
packageversie.

### 6.4 Loginpagina

In `babybuddy/templates/registration/login.html`:

- Als `OIDC_ENABLED`:
  - knop “Sign in with {{ provider_name }}” naar de OIDC-initiatie-URL.
- Als `OIDC_DISABLE_LOCAL_LOGIN`:
  - lokaal formulier en “Forgot your password?” verbergen;
  - duidelijke melding dat login via de SSO-provider gaat.

Geen nieuwe icoonfont nodig; bestaande Bootstrap-buttonclasses gebruiken.

---

## 7. Tests

Nieuwe testmodule `babybuddy/tests/tests_oidc.py`.

### Unit/integratietests

1. **OIDC uit**
   - `/oidc/...` bestaat niet.
   - Loginpagina toont geen SSO-knop.
   - Lokale login werkt ongewijzigd.

2. **OIDC aan**
   - Loginpagina toont SSO-knop.
   - `/oidc/authenticate/` redirect naar de geconfigureerde authorization endpoint
     met state/nonce.
   - Callback met gemockte token/userinfo-response:
     - maakt user + `OIDCIdentity`;
     - zet onbruikbaar wachtwoord;
     - geeft geen staff/superuser-rechten zonder mapping;
     - logt user in.

3. **Herhaalde login**
   - Zelfde `issuer` + `sub` hergebruikt dezelfde user.
   - Gewijzigde `preferred_username` maakt geen nieuwe user.
   - Gewijzigde e-mail/naam wordt bijgewerkt.

4. **Beveiliging**
   - Ontbrekende `sub` → login geweigerd.
   - Ongeldige state/nonce → login geweigerd.
   - `is_active=False` → login geweigerd.
   - Verlopen access → login geweigerd.
   - Bestaande lokale user metzelfde e-mail/username wordt niet automatisch
     gekoppeld.

5. **Username-collision**
   - Twee verschillende `sub`’s met dezelfde `preferred_username` krijgen unieke
     usernames.

6. **Groepsmapping**
   - `groups`-claim mapt naar staff/superuser/caregiver/read-only.
   - Verwijderen uit groep verwijdert de beheerde rol.
   - Zonder mapping blijven rechten ongewijzigd.

7. **Coexistentie**
   - API-token-auth blijft werken.
   - `REVERSE_PROXY_AUTH`-tests blijven groen.
   - Lokale login blijft werken als `OIDC_DISABLE_LOCAL_LOGIN=False`.

8. **Configuratie**
   - `OIDC_ENABLED=True` zonder verplichte variabelen geeft duidelijke fout.

9. **Logout**
   - Lokale logout blijft POST-only.
   - Met `OIDC_OP_LOGOUT_ENDPOINT` volgt redirect naar de juiste URL.

### Commando’s voor verificatie

```bash
pipenv install --dev
pipenv run python manage.py test babybuddy.tests.tests_oidc --settings=babybuddy.settings.test
gulp lint
gulp test
```

Geen netwerkrequests in tests: token exchange en userinfo worden gemockt.

---

## 8. Documentatie

Nieuwe pagina `docs/configuration/oidc.md` met:

- Overzicht van OIDC-login.
- Waarschuwing dat het standaard uit staat.
- Volledige env-variabelentabel.
- Authelia-clientconfiguratie.
- Redirect-URI’s.
- Claim-mapping en rol-mapping.
- Uitleg dat API-tokens blijven werken.
- Uitleg dat lokale login blijft werken.
- Logout-gedrag.
- Troubleshooting:
  - redirect_uri mismatch
  - issuer/audience-fout
  - JWKS/TLS-fout
  - gebruiker heeft geen rechten
  - username-collision
- Beveiligingsadvies.

Daarnaast:

- `mkdocs.yml`: `configuration/oidc.md` toevoegen.
- `docs/configuration/security.md`: korte sectie “OIDC vs reverse proxy auth”.

---

## 9. Git- en PR-workflow

### Branch

```bash
git fetch upstream
git checkout -b feat/oidc-sso upstream/master
```

### Voorgestelde commits

1. `chore(deps): add mozilla-django-oidc`
2. `feat(auth): add OIDC identity model and backend`
3. `feat(auth): add optional OIDC login flow`
4. `feat(auth): map OIDC groups to Baby Buddy roles`
5. `test(auth): cover OIDC login and provisioning`
6. `docs: document OIDC configuration with Authelia`

### PR aanmaken

```bash
git push -u origin feat/oidc-sso

gh pr create \
  --repo babybuddy/babybuddy \
  --base master \
  --head Daltonganger:feat/oidc-sso \
  --title "feat(auth): add optional OIDC/SSO login" \
  --body-file /tmp/opencode/oidc-pr-body.md
```

### PR-titel

`feat(auth): add optional OIDC/SSO login`

### PR-body (concept)

```markdown
## Summary

Adds optional OpenID Connect (OIDC) login so Baby Buddy can be used with
Authelia and other OIDC providers, while keeping local login, API token
authentication and reverse-proxy authentication unchanged.

Closes #907 (partially; SSO via OIDC).

## What changed

- Added optional `mozilla-django-oidc` integration, disabled by default.
- Added `OIDCIdentity` model keyed on `(issuer, subject)`.
- Added OIDC login button to the login page.
- Added optional group-to-role mapping for staff/superuser/caregiver/read-only.
- Added optional logout redirect to the provider's end-session endpoint.
- Added documentation with an Authelia configuration example.
- Added tests for provisioning, identity linking, security checks and coexistence.

## Configuration

OIDC is opt-in via `OIDC_ENABLED=True`. See `docs/configuration/oidc.md`.

## Security notes

- Existing local accounts are not auto-linked by email or username.
- New OIDC users receive no privileges unless group mapping is configured.
- `sub` is required and used as the stable identity.
- API token authentication is unaffected.

## Testing

- `gulp lint`
- `gulp test`
- Manual test against Authelia:
  - first login creates user
  - second login reuses user
  - role mapping works
  - logout works
  - API token still works

## Breaking changes

None. OIDC is disabled by default.

## Related

- #907 Feature request: SSO support
- #973 Add django-allauth support (alternative approach)
```

---

## 10. Verificatiechecklist

Na implementatie zou je dit moeten kunnen controleren:

- [ ] `OIDC_ENABLED=False` → geen nieuwe URLs, geen knop, alle bestaande tests
      groen.
- [ ] `OIDC_ENABLED=True` → loginpagina toont SSO-knop.
- [ ] Authelia-client heeft exact `https://<host>/oidc/callback/` als
      redirect-URI.
- [ ] Eerste login maakt user + `OIDCIdentity` aan.
- [ ] Tweede login hergebruikt dezelfde user.
- [ ] Nieuwe user heeft standaard geen staff/superuser-rechten.
- [ ] Groepsmapping werkt zoals gedocumenteerd.
- [ ] Lokale login blijft werken (tenzij expliciet uitgeschakeld).
- [ ] API-token blijft werken.
- [ ] `REVERSE_PROXY_AUTH` blijft werken.
- [ ] Verlopen access en inactive users worden geweigerd.
- [ ] Geen secrets in commits, logs of templates.
- [ ] `Pipfile` en `requirements.txt` zijn in sync.
- [ ] `gulp lint` en `gulp test` slagen.
- [ ] Documentatie bouwt en is toegevoegd aan `mkdocs.yml`.

---

## 11. Open punten voor review

Deze punten zouden expliciet in de PR-discussie moeten staan:

1. **Librarykeuze:** `mozilla-django-oidc` vs `django-allauth` (upstream PR
   #973).
2. **Default rol voor nieuwe OIDC-users:** geen rechten (aanbevolen) vs
   read-only vs caregiver.
3. **Automatische groepssync:** moeten rollen bij elke login worden overschreven
   of alleen bij aanmaak?
4. **Bestaande accounts koppelen:** alleen via `OIDCIdentity` (aanbevolen) of
   optioneel via admin-actie.
5. **Logout:** alleen lokaal of ook Authelia-sessie beëindigen?
6. **Session refresh:** `SessionRefresh`-middleware wel/niet toevoegen; zo ja,
   `/api/` uitsluiten.
7. **Meerdere providers:** nu niet; ontwerp met `issuer` in `OIDCIdentity` maakt
   het later mogelijk.
