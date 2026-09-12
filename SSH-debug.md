# 🔧 SSH ei tööta? Käi kontroll läbi

Kontrolli asju samas järjekorras, nagu need laboris seadistasid. **Ära loo uut võtit ega muuda serverit enne, kui oled kontrollinud, mis juba olemas on.**

**Sinu noodi konto:** kasutaja `kasutaja`
**Esmane konto parool:** `kasutaja`
**Root-kontot ei kasutata:** vajadusel kasuta `sudo <käsk>`
**Noodi IP:** leia Proxmoxi konsoolist käsuga `ip a` või küsi õpetajalt
**Terminal:** VS Code’i vaiketerminal on tavaliselt PowerShell; võimalik on kasutada ka Git Bashi.

Asenda allpool `<proxmox1-IP>` päris noodi IP-aadressiga.

## Ülevaade

| Samm | Kontrollid | Käsk (Git Bash) | Oodatud tulemus |
|---|---|---|---|
| 1 | ulatuvus noodini | `nc -zv <IP> 22` | port avatud |
| 2 | võti kliendil | `ls -l ~/.ssh/kursus_ed25519*` | privaat + avalik olemas |
| 3 | SSH config | `cat ~/.ssh/config` | Host + User + IdentityFile |
| 4 | login ja viga | `ssh -vvv -i ~/.ssh/kursus_ed25519 kasutaja@<IP>` | `Server accepts key` |
| 5 | võti nooti | `ssh-copy-id -i ~/.ssh/kursus_ed25519.pub kasutaja@<IP>` | küsib korra konto parooli |
| 6 | noodi pool | `cat ~/.ssh/authorized_keys` + logi | võti kohal, õigused 600 |
| 7 | lõppkontroll | `ssh proxmox1` · `ansible ... ping` | sisse ilma konto parooolita |

Detailid, PowerShelli vasted ja veatabelid on iga sammu all.

***

## 1️⃣ Kas jõuad noodini?

Nood asub kooli VPN-i taga. Kontrolli esmalt SSH-porti 22 — `ping` võib olla blokeeritud, kuid SSH võib sellest hoolimata töötada.

```bash
# Git Bash
nc -zv <proxmox1-IP> 22
```

```powershell
# PowerShell
Test-NetConnection <proxmox1-IP> -Port 22
```

PowerShellis otsi tulemust:

```text
TcpTestSucceeded : True
```

- ✅ `True` või Git Bashis `succeeded` → võrguühendus SSH-ni toimib; jätka sammuga 2.
- ❌ `False`, `timed out` või `No route to host` → ava OpenVPN ja vajuta **Connect**. Seejärel kontrolli, et kasutad õiget VM/noodi IP-aadressi.
- ⚠️ `Connection refused` → jõuad masinani, kuid SSH-server ei kuula. Mine sammu 6 juurde.

> Kasuta VM-i/noodi IP-aadressi, mitte tingimata Proxmoxi veebiliidese või hostmasina IP-d.

***

## 2️⃣ Kas sinu võti on Windowsis olemas?

Laboris lõite võtme nimega `kursus_ed25519`. **Ära loo uut võtit**, kui vana on olemas.

```bash
# Git Bash
ls -l ~/.ssh/kursus_ed25519 ~/.ssh/kursus_ed25519.pub
```

```powershell
# PowerShell
Get-ChildItem "$env:USERPROFILE\.ssh\kursus_ed25519*"
```

Õige tulemus sisaldab kahte faili:

```text
kursus_ed25519
kursus_ed25519.pub
```

- ✅ Mõlemad failid olemas → jätka sammuga 3.
- ⚠️ Ainult `kursus_ed25519.pub` olemas → privaatvõti puudub. Kontrolli, kas kasutasid laboris mõnda muud arvutit, Git Bashi, WSL-i või teise nimega võtit.
- ❌ Mõlemad puuduvad → alles siis loo uus võtmepaar. Pane privaatvõtmele passphrase ja jäta see meelde.

```bash
# Git Bash
ssh-keygen -t ed25519 -f ~/.ssh/kursus_ed25519
```

```powershell
# PowerShell
ssh-keygen -t ed25519 -f "$env:USERPROFILE\.ssh\kursus_ed25519"
```

> Fail `kursus_ed25519` on **privaatvõti**. Ära saada seda õpetajale, ära lisa GitHubi/GitLabi ja ära kopeeri seda nooti. Serverisse lisatakse ainult fail `kursus_ed25519.pub`.

### Privaatvõtme õigused

Git Bashis paranda õigused alati:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/kursus_ed25519
```

PowerShellis tee seda ainult siis, kui `ssh` kurdab näiteks `permissions are too open` või `UNPROTECTED PRIVATE KEY FILE`:

```powershell
$k = "$env:USERPROFILE\.ssh\kursus_ed25519"
icacls $k /inheritance:r
icacls $k /setowner "$env:USERNAME"
icacls $k /grant:r "$($env:USERNAME):(R)"
icacls $k /remove:g "BUILTIN\Users" "Everyone" "NT AUTHORITY\Authenticated Users"
```

***

## 3️⃣ Kas SSH config on õige?

Laboris seadistasite tõenäoliselt failis `~/.ssh/config` hostid `proxmox1`, `proxmox2` ja `proxmox3`.

```bash
# Git Bash
cat ~/.ssh/config
```

```powershell
# PowerShell
Get-Content "$env:USERPROFILE\.ssh\config"
```

Kui fail puudub, saad veateate. See tähendab ainult, et config-faili pole või see on teises keskkonnas; enne uue faili tegemist testi sammus 4 otse IP-aadressiga.

Iga noodi plokk peab olema umbes selline:

```sshconfig
Host proxmox1
    HostName <proxmox1-IP>
    User kasutaja
    IdentityFile ~/.ssh/kursus_ed25519
    IdentitiesOnly yes
```

Näiteks kolme noodi puhul:

```sshconfig
Host proxmox1
    HostName <proxmox1-IP>
    User kasutaja
    IdentityFile ~/.ssh/kursus_ed25519
    IdentitiesOnly yes

Host proxmox2
    HostName <proxmox2-IP>
    User kasutaja
    IdentityFile ~/.ssh/kursus_ed25519
    IdentitiesOnly yes

Host proxmox3
    HostName <proxmox3-IP>
    User kasutaja
    IdentityFile ~/.ssh/kursus_ed25519
    IdentitiesOnly yes
```

PowerShellis töötab üldiselt ka `~/.ssh/kursus_ed25519`, kuid kui sellega on probleem, kasuta täisteed:

```sshconfig
IdentityFile C:/Users/<Windowsi-kasutajanimi>/.ssh/kursus_ed25519
```

Windowsi kasutajakataloogi näed käsuga:

```powershell
$env:USERPROFILE
```

***

## 4️⃣ Proovi login’i ja loe viga

`-vvv` tähendab maksimaalset SSH kliendi debug-väljundit. Test sunnib SSH-d kasutama just õiget võtit.

```bash
# Git Bash
ssh -vvv -i ~/.ssh/kursus_ed25519 -o IdentitiesOnly=yes kasutaja@<proxmox1-IP>
```

```powershell
# PowerShell
ssh -vvv -i "$env:USERPROFILE\.ssh\kursus_ed25519" -o IdentitiesOnly=yes kasutaja@<proxmox1-IP>
```

Vaata eriti viimaseid ridu.

| Näed | Tähendus | Järgmine samm |
|---|---|---|
| `Server accepts key` | Server tunnistas avaliku võtme õigeks | Jätka; võtmepõhine autentimine töötab |
| `Enter passphrase for key ...` | Küsitakse sinu arvutis oleva privaatvõtme parooli | Sisesta võtme passphrase; see on õige |
| Linuxi shell avaneb | SSH töötab | Kontrolli sammu 7 abil alias ja Ansible |
| `Permission denied (publickey)` | Server ei aktsepteerinud sinu võtit | Samm 5 |
| `Permission denied (publickey,password)` | Võti ei töötanud; parool võib olla lubatud | Samm 5 või 6 |
| `kasutaja@<IP>'s password:` | SSH läks konto parooli peale, sest võti ei töötanud | Samm 5 |
| `Connection timed out` | VPN, võrk või IP-aadress on vale | Samm 1 |
| `Connection refused` | SSH-server ei tööta või ei kuula pordil 22 | Samm 6 |

> `Server accepts key` on hea märk. Kui pärast seda küsitakse passphrase’i, sisesta **võtme passphrase**, mitte noodi konto parooli.

***

## 5️⃣ Lisa avalik võti nooti

Tee see samm **ainult siis**, kui sammu 4 test näitas, et võti ei ole serveris või seda ei aktsepteerita.

See on tavaliselt ainus kord, kus kasutad noodi konto parooli `kasutaja`: avalik võti lisatakse noodi faili `~/.ssh/authorized_keys`.

```bash
# Git Bash
ssh-copy-id -i ~/.ssh/kursus_ed25519.pub kasutaja@<proxmox1-IP>
```

```powershell
# PowerShell
Get-Content "$env:USERPROFILE\.ssh\kursus_ed25519.pub" |
  ssh kasutaja@<proxmox1-IP> "install -d -m 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

Käsu ajal küsitakse:

```text
kasutaja@<proxmox1-IP>'s password:
```

Sisesta:

```text
kasutaja
```

Kui sul on kolm nooti, korda sama käsku iga IP-aadressi jaoks:

```text
<proxmox1-IP>
<proxmox2-IP>
<proxmox3-IP>
```

Pärast seda korda alati sammu 4 võtmega testi. Ainult siis saad kindlalt öelda, et autentimine töötab.

***

## 6️⃣ Kui ikka ei tööta

Kui parooliga sisselogimine töötab, mine noodi sisse ja kontrolli olukorda **kaugmasinas**.

```bash
# Logi sisse konto parooliga, kui võti veel ei tööta
ssh kasutaja@<proxmox1-IP>
```

### Avalik võti

```bash
ls -la ~/.ssh
cat ~/.ssh/authorized_keys
```

Fail `~/.ssh/authorized_keys` ei tohi olla tühi ning peab sisaldama sinu avaliku võtme ühte pikka rida, mis algab tavaliselt nii:

```text
ssh-ed25519 AAAAC3...
```

### Õigused

```bash
ls -ld ~ ~/.ssh
ls -l ~/.ssh/authorized_keys
```

Paranda õigused:

```bash
chmod go-w ~
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

Õige tulemus on tavaliselt umbes selline:

```text
drwxr-xr-x ... /home/kasutaja
drwx------ ... /home/kasutaja/.ssh
-rw------- ... /home/kasutaja/.ssh/authorized_keys
```

Kodukaust ei pea olema tingimata `700`, kuid kasutaja grupp ega teised kasutajad ei tohi sinna kirjutada.

### SSH teenus ja logid

Ubuntu/Debiani süsteemis on teenuse nimi tavaliselt `ssh`; mõnes süsteemis kasutatakse `sshd`.

```bash
sudo systemctl status ssh --no-pager
```

Kui see ütleb, et teenust ei leitud:

```bash
sudo systemctl status sshd --no-pager
```

Kontrolli teenuse logi kohe pärast ebaõnnestunud login’i:

```bash
sudo journalctl -u ssh -e --no-pager | tail -20
```

Kui seal vajalikku infot pole:

```bash
sudo journalctl -u sshd -e --no-pager | tail -20
```

Tüüpilised logiread:

| Logis näed | Tähendus | Lahendus |
|---|---|---|
| `bad ownership or modes for directory .../.ssh` | `.ssh` või kodukataloogi õigused on valed | Käivita õiguste parandamise käsud |
| `Failed publickey for kasutaja` | Server ei leidnud sobivat avalikku võtit | Kontrolli `authorized_keys`; korda sammu 5 |
| `Accepted publickey for kasutaja` | Võti on serveris ja töötab | Kontrolli Windowsi/VS Code’i config’i |
| `Connection closed` pärast autentimist | Autentimine võis töötada, kuid sessioon katkeb muul põhjusel | Vaata täielikku `journalctl` logi ja VS Code Remote-SSH väljundit |

Kontrolli ka aktiivseid SSH seadeid:

```bash
sudo sshd -T | grep -Ei 'passwordauthentication|pubkeyauthentication|authorizedkeysfile'
```

Oluline rida:

```text
pubkeyauthentication yes
```

***

## 7️⃣ Lõppkontroll

Kui võtmega login toimib, testi hosti nime kaudu:

```bash
ssh proxmox1
```

Kui see küsib ainult sinu **võtme passphrase’i**, on kõik korras.

Seejärel testi Ansible’iga:

```bash
ansible -i inventory.ini all -m ansible.builtin.ping
```

Oodatud tulemus on iga noodi kohta:

```text
SUCCESS => {
    "ping": "pong"
}
```

Kui `ssh proxmox1` töötab, kuid Ansible küsib noodi konto parooli või annab `UNREACHABLE`, kontrolli `inventory.ini`-s kasutajat ja privaatvõtme asukohta. Näide:

```ini
[proxmox]
proxmox1
proxmox2
proxmox3

[proxmox:vars]
ansible_user=kasutaja
ansible_ssh_private_key_file=~/.ssh/kursus_ed25519
```

***

## 💡 Kaks eri parooli

| Küsimus | Millist parooli küsitakse? | Mida see tähendab? |
|---|---|---|
| `kasutaja@<IP>'s password:` | Noodi konto parool: `kasutaja` | Võti ei töötanud või seda veel ei kasutata |
| `Enter passphrase for key ...` | Sinu Windowsi arvutis oleva võtme passphrase | Võtmepõhine SSH töötab |
| `sudo password for kasutaja:` | Noodi kasutaja `kasutaja` konto parool | Käivitad Linuxis administraatoriõigusega käsku |

`Enter passphrase for key ...` ei saada sinu võtme parooli serverisse. See avab privaatvõtme lokaalselt sinu Windowsi arvutis.

## `ssh-agent` hiljem

Kui ühendus juba töötab, saad võtme passphrase’i mugavamaks teha `ssh-agent`iga.

Git Bashis:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/kursus_ed25519
```

PowerShellis:

```powershell
Start-Service ssh-agent
ssh-add "$env:USERPROFILE\.ssh\kursus_ed25519"
```

Sisesta võtme passphrase üks kord. Pärast seda kasutavad `ssh`, VS Code Remote - SSH ja Ansible sama mälus olevat võtit ning passphrase’i ei küsita iga ühenduse korral.
