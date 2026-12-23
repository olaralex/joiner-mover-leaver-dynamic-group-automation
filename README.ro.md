# Laborator Joiner-Mover-Leaver în Microsoft Entra ID

**Română** | [English](README.en.md)

Laborator de administrare a identităților (IAM) care simulează ciclul de viață al angajaților dintr-o firmă fictivă: angajare, transfer, concediu și plecare. Pașii sunt făcuți manual în Microsoft Entra admin center, apoi reluați cu grupuri dinamice, care mută singure accesul.

## Cuprins

- [Ce demonstrează](#ce-demonstrează)
- [Mediul de lucru](#mediul-de-lucru)
- [Partea 1: ciclul de viață făcut manual](#partea-1-ciclul-de-viață-făcut-manual)
- [Partea 2: ciclul de viață automatizat](#partea-2-ciclul-de-viață-automatizat)
- [Erori întâlnite](#erori-întâlnite)
- [Limitări](#limitări)
- [Concluzii](#concluzii)
- [Surse de inspirație](#surse-de-inspirație)

## Ce demonstrează

| Scenariu | Utilizator | Rezultat |
|---|---|---|
| Joiner (angajare) | Ioana Matei | Contul primește un singur grup, cel al rolului |
| Mover (transfer) | Mihai Ionescu | Accesul vechi rămas după transfer (*privilege creep*) este găsit și retras |
| Leaver (plecare) | Elena Radu | Cont dezactivat, sesiuni revocate, grup retras, conectare refuzată |
| Concediu și revenire | Ana Popescu | Acces suspendat, apoi reluat |
| Escaladare de privilegii | Cont Test | Adăugarea într-un grup privilegiat este găsită în audit log |
| Ciclu automatizat | Dan Marin | Schimbarea departamentului și dezactivarea contului schimbă singure grupurile |

## Mediul de lucru

Laboratorul folosește două tenanturi Entra separate, pentru că trialul P2 s-a activat în altă organizație decât cea din Partea 1.

| | Partea 1 | Partea 2 |
|---|---|---|
| Licență | Entra ID Free | Entra ID P2 (trial) |
| Grupuri | Security, membri adăugați manual (`SG-*`) | Security, membri calculați din atribute (`DG-*`) |

Angajații sunt fictivi. În capturi sunt acoperite domeniile, numele organizației, adresa personală și identificatorii.

## Partea 1: ciclul de viață făcut manual

### Pregătirea tenantului

Administrarea se face dintr-un cont dedicat, `admin.lab`, separat de contul personal.

![Lista de utilizatori cu Admin Lab și contul inițial](screenshots/01-tenant-users.png)

Accesul este organizat în cinci grupuri de securitate, cu membri adăugați manual (*Assigned*): `SG-Operations`, `SG-HR`, `SG-Finance`, `SG-IT-Support` și `SG-IT-Security`.

![Crearea grupului SG-IT-Security](screenshots/02-new-security-group.png)

![Cele cinci grupuri de securitate](screenshots/03-security-groups.png)

Angajații fictivi primesc un departament și un post. Tabelul ține loc de sistem HR: el spune ce acces trebuie să aibă fiecare.

| Utilizator | Departament | Post | Grup |
|---|---|---|---|
| Ana Popescu | Operations | Technician | `SG-Operations` |
| Mihai Ionescu | HR | HR Analyst | `SG-HR` |
| Elena Radu | Finance | Finance Analyst | `SG-Finance` |
| Radu Dobre | IT | IT Admin | `SG-IT-Support` |
| Cont Test | - | - | niciunul |

![Crearea contului lui Mihai Ionescu, HR Analyst](screenshots/04-create-mihai-hr.png)

![Crearea contului Cont Test, fără departament](screenshots/05-create-cont-test.png)

### Joiner: Ioana Matei

Ioana Matei se angajează ca Technician în Operations.

![Crearea contului Ioanei Matei](screenshots/06-joiner-create-ioana.png)

Conectarea cu noul cont arată un singur grup, `SG-Operations`. Acesta este principiul *least privilege*: accesul vine din rol.

![Ioana Matei vede doar grupul SG-Operations](screenshots/07-joiner-ioana-one-group.png)

Audit log-ul înregistrează `Add user` și, după o secundă, `Add member to group`.

![Audit log cu Add user și Add member to group](screenshots/08-joiner-audit-log.png)

### Mover: Mihai Ionescu

Mihai Ionescu trece din HR în Finance. Contul este adăugat intenționat în grupul nou fără să fie scos din cel vechi. Rezultatul este *privilege creep*: accesul vechi supraviețuiește transferului.

![Mihai Ionescu în SG-Finance și SG-HR în același timp](screenshots/09-mover-privilege-creep.png)

După corectare, `SG-HR` nu mai are membri, iar Mihai rămâne în `SG-Finance`.

![SG-HR fără membri](screenshots/10-mover-sg-hr-empty.png)

![SG-Finance cu Elena Radu și Mihai Ionescu](screenshots/11-mover-sg-finance-members.png)

### Leaver: Elena Radu

Punctul de plecare este o sesiune deschisă în portalul My Apps.

![Sesiunea deschisă a Elenei Radu](screenshots/12-leaver-elena-active-session.png)

Contul este dezactivat, apoi sesiunile sunt revocate.

![Cont dezactivat și confirmarea revocării sesiunilor](screenshots/13-leaver-disabled-revoke-sessions.png)

Grupul `SG-Finance` este încă atribuit, deci dezactivarea singură nu retrage și accesul. Calitatea de membru se scoate separat.

![SG-Finance apare încă în profilul Elenei](screenshots/14-leaver-elena-group-before-removal.png)

![Scoaterea Elenei din SG-Finance](screenshots/15-leaver-remove-from-group.png)

O conectare nouă este refuzată. Contul rămâne dezactivat, nu șters, ca să poată fi investigat.

![Conectarea Elenei Radu este refuzată](screenshots/16-leaver-sign-in-blocked.png)

### Concediu și revenire: Ana Popescu

La concediu se suspendă accesul, dar grupul se păstrează.

![Ana Popescu în SG-Operations](screenshots/17-leave-ana-group-kept.png)

![Revocarea sesiunilor Anei Popescu](screenshots/18-leave-ana-revoke-sessions.png)

Cât timp contul este dezactivat, conectarea eșuează.

![Conectarea Anei Popescu este refuzată](screenshots/19-leave-ana-sign-in-blocked.png)

La revenire, contul este reactivat și conectarea funcționează din nou.

![Ana Popescu conectată după revenire](screenshots/20-leave-ana-back.png)

### Incident: escaladare de privilegii

`Cont Test` este adăugat în grupul privilegiat `SG-IT-Security`, fără nicio cerere HR. Evenimentele de mai jos vin din audit log-ul exportat pentru acest cont, pe 22 decembrie 2026.

| Ora (UTC) | Activitate | Autor | Detaliu |
|---|---|---|---|
| 20:15:33 | `Update PasswordProfile` | `admin.lab` | Schimbarea parolei devine obligatorie |
| 20:15:33 | `Add user` | `admin.lab` | Contul este creat |
| **21:17:28** | **`Add member to group`** | `admin.lab` | **Adăugat în `SG-IT-Security`** |
| 21:20:41 | `Update StsRefreshTokenValidFrom Timestamp` | `admin.lab` | Sesiunile sunt revocate |
| 21:20:41 | `Update user` | `admin.lab` | Aceeași revocare, văzută ca modificare a contului |

- **Detectare:** evenimentul `Add member to group` din audit log.
- **Impact:** un cont fără rol în firmă ajunge într-un grup privilegiat.
- **Limitare:** sesiunile sunt revocate după 3 minute și 13 secunde.
- **Cauză:** o schimbare făcută direct de administrator, fără cerere aprobată (simulată).
- **Prevenire:** aprobare pentru grupurile privilegiate și alertă la orice membru nou.

## Partea 2: ciclul de viață automatizat

### Grupuri dinamice

Membrii sunt calculați din atributele contului. Regula pentru `DG-HR`:

```text
(user.department -eq "HR") -and (user.accountEnabled -eq true)
```

Condiția `accountEnabled` scoate automat din grup un cont dezactivat.

![Regula dinamică pentru DG-HR](screenshots/21-dynamic-rule-hr.png)

![Grupurile dinamice DG-Finance, DG-HR și DG-IT-Admins](screenshots/22-dynamic-groups.png)

În acest tenant, Mihai Ionescu are departamentul Finance. Regula îl adaugă în `DG-Finance`, pe lângă grupul manual `SG-Finance`.

![Mihai Ionescu în DG-Finance și SG-Finance](screenshots/25-mihai-dynamic-group.png)

### Acces la aplicație prin grupuri

Aplicația `Portal-Laborator` este atribuită celor trei grupuri dinamice, nu unor utilizatori individuali.

![Grupurile atribuite aplicației Portal-Laborator](screenshots/23-app-assigned-groups.png)

### Conditional Access

Politica `CA01-Toti-MFA` se aplică tuturor utilizatorilor. Contul de administrator este exclus, ca să nu se poată bloca singur. Captura arată politica în *Report-only*, înainte de alegerea resurselor țintă, deci MFA nu este încă impus prin ea.

![Politica CA01-Toti-MFA în Report-only](screenshots/28-conditional-access-ca01.png)

### Ciclul complet: Dan Marin

| Etapă | Singura acțiune manuală | Ce face Entra |
|---|---|---|
| Joiner | Cont creat cu departamentul HR | Îl adaugă în `DG-HR` |
| Mover | Departamentul devine Finance | Îl scoate din `DG-HR` și îl adaugă în `DG-Finance` |
| Leaver | Cont dezactivat | Îl scoate din `DG-Finance` |

**Joiner.** Contul este creat fără niciun grup ales manual și ajunge în `DG-HR`.

![Crearea contului lui Dan Marin în HR](screenshots/29-dan-create-hr.png)

![Dan Marin în DG-HR](screenshots/30-dan-joins-dg-hr.png)

![Dan Marin își vede grupul dinamic DG-HR](screenshots/31-dan-my-groups.png)

**Mover.** Se schimbă doar datele postului. Spre deosebire de Partea 1, accesul vechi dispare singur.

![Departamentul lui Dan Marin devine Finance](screenshots/32-dan-department-finance.png)

![DG-HR rămâne fără membri](screenshots/33-dg-hr-empty.png)

![Dan Marin apare în DG-Finance](screenshots/34-dg-finance-three-members.png)

**Leaver.** După dezactivare, contul nu mai îndeplinește regula și iese din `DG-Finance`.

![Contul lui Dan Marin este dezactivat](screenshots/35-dan-disabled.png)

![Validate Rules arată că Dan Marin nu mai este în grup](screenshots/36-validate-rule-not-in-group.png)

![DG-Finance după plecarea lui Dan Marin](screenshots/37-dg-finance-after-leaver.png)

## Erori întâlnite

**`AADSTS900023` la testarea aplicației.** Adresa de conectare conținea încă textul `TENANT_ID` din exemplu. Trebuie înlocuit cu Directory (tenant) ID, iar `CLIENT_ID` cu Application (client) ID, ambele din pagina Overview a aplicației.

![Eroarea AADSTS900023](screenshots/24-error-aadsts900023.png)

**Eroarea 403, „This web app is stopped”.** Pagina deschisă în timpul testelor era oprită și nu accepta cereri.

![Eroarea 403, aplicație web oprită](screenshots/26-error-403-app-stopped.png)

**Cont blocat la alegerea contului.** Browserul păstra conturi din ambele tenanturi, iar cel ales, Elena Radu, era contul dezactivat în Partea 1. O fereastră privată separată pentru fiecare utilizator evită confuzia.

![Conturi din ambele tenanturi în același browser](screenshots/27-account-picker-locked.png)

## Limitări

- Capturile nu includ o conectare reușită în `Portal-Laborator` și nici refuzul unui utilizator neatribuit.
- Conditional Access este documentat doar în *Report-only*.
- Pentru incident, jurnalul exportat arată revocarea sesiunilor, dar nu și scoaterea contului din grup sau dezactivarea lui.
- Laboratorul nu include un access review.

## Concluzii

1. Un transfer are doi pași: acces nou și acces retras. Al doilea este cel uitat.
2. Dezactivarea contului oprește conectările noi, dar grupurile trebuie retrase separat dacă sunt administrate manual.
3. La concediu se suspendă accesul; la plecare se și retrage.
4. Grupurile dinamice elimină pasul uitat, cu condiția ca datele HR să fie corecte.

## Surse de inspirație

- [Entra-ID-IAM-Security-Lab](https://github.com/theBeardedITguy-Rick/Entra-ID-IAM-Security-Lab)
- [JML Dynamic Group Automation Lab](https://github.com/felipearborestrepo/-JML-Dynamic-Group-Automation-Lab-Joiner-Mover-Leaver-)
- [sailpoint-iiq-lifecycle-demo](https://github.com/ndeya97/sailpoint-iiq-lifecycle-demo)
