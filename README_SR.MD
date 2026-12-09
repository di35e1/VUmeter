Za one koji nisu savladali ruski: [engleska verzija je ovde](README_EN.MD).

Srpska verzija: [README_SR.MD](README_SR.MD).

# VU Meter

Alat za praćenje nivoa zvuka i analizu frekvencija u realnom vremenu za macOS. Aplikacija omogućava praćenje glasnoće, sprečavanje preopterećenja (klipinga) i snimanje zvuka visokog kvaliteta.

<img src="./screenshot.png" alt="VU Meter App" width="600">

[▶ Pogledajte demo video](https://github.com/user-attachments/assets/5fdd9148-fc0a-492e-b3ee-05eab52a1db5)

## Glavne mogućnosti

* **Indikatori nivoa (VU Meter)**: Odvojeno praćenje levog (L) i desnog (R) kanala.
  * *Zelena*: Bezbedan nivo signala.
  * *Žuta/Narandžasta*: Optimalan nivo za snimanje.
  * *Crvena*: Vršne vrednosti.
  * Uključuje funkciju *Peak Hold* (tanke crvene crtice) koja prikazuje najglasniji trenutak u proteklom periodu.
* **Analizator spektra**: Vizuelizacija raspodele frekvencija od 20 Hz (bas) do 20 kHz (visoke frekvencije) u realnom vremenu.
* **Režimi prikaza (Metering)**:
  * *RMS + PEAK* (podrazumevano): Kontrola subjektivne glasnoće.
  * *PEAKs + RMS*: Stroga kontrola vrhova radi zaštite od preopterećenja (na primer, kod naglih zvukova ili eksplozivnih suglasnika).
* **Integration Time**: Podešavanje glatkoće i brzine reakcije indikatora (podrazumevano 50 ms).
* **Snimanje zvuka (Rec)**: Snimanje u WAV formatu uz automatsko čuvanje fajlova u direktorijum `~/Records`.

## Kako se koristi

* **Snimanje:** kliknite dugme **Rec** ili pritisnite `Cmd+R`. Ponovni pritisak zaustavlja snimanje. WAV fajlovi se čuvaju u `~/Records/<datum>/`.
* **Analizator spektra:** `Cmd+=` uključuje i isključuje spektar; na numeričkoj tastaturi radi `Cmd+Plus`.
* Ako se indikatori ne pomeraju, proverite izabrani ulazni uređaj u podešavanjima zvuka za macOS i dozvolu za pristup mikrofonu.

## Zahtevi i zavisnosti

Za pokretanje izvornog koda i izgradnju aplikacije potrebno je:
* **Operativni sistem**: macOS
* **Python**: 3.8+
* **Sistemski alati**: `bash`, `sed`, `codesign`, `hdiutil`, `osascript` (ugrađeni u macOS).

Instalacija potrebnih Python biblioteka:
```bash
pip3 install PyQt6 numpy scipy sounddevice pyinstaller
```

## Pokretanje bez izgradnje

Posle instalacije zavisnosti aplikacija se može pokrenuti direktno iz izvornog koda:

```bash
python3 VUmeter3.py
```

## Izgradnja

Otvorite Terminal, pređite u direktorijum projekta i pokrenite:
```bash
chmod +x build_VUmeter.sh
./build_VUmeter.sh
```
Faze rada skripte
PyInstaller: kompajlira kod u paket VU Meter.app bez prikazivanja prozora konzole.

Zakrpa za Info.plist: dodaje ključ NSMicrophoneUsageDescription, obavezan za macOS. Bez njega sistem će blokirati pristup mikrofonu i analizator spektra neće raditi.

Codesign: ponovo potpisuje paket aplikacije radi zaobilaženja osnovnih ograničenja Gatekeepera.

Kreiranje DMG-a: pakuje aplikaciju u sliku diska. Pomoću AppleScripta skripta automatski podešava veličinu prozora i pozicionira ikone na prilagođenoj pozadini.

Važno: tokom procesa skripta će pauzirati Terminal. Moći ćete vizuelno da proverite raspored ikona u otvorenom DMG prozoru i, po potrebi, da ih pomerite mišem. Posle toga pritisnite bilo koji taster u Terminalu da završite izgradnju.

## Ako macOS blokira aplikaciju

* **Nema pristupa mikrofonu:** otvorite „Sistemska podešavanja“ → „Privatnost i bezbednost“ → „Mikrofon“ i dozvolite pristup za VU Meter.
* **Gatekeeper ne dozvoljava otvaranje aplikacije:** kliknite desnim tasterom miša na aplikaciju i izaberite „Otvori“. Ako macOS i dalje blokira pokretanje, dozvolite ga u „Sistemska podešavanja“ → „Privatnost i bezbednost“.

## Licenca i odricanje od odgovornosti

Projekat se distribuira pod licencom [MIT](LICENSE).  
Program se pruža „kakav jeste“ (AS IS), bez ikakvih garancija. Autor ne snosi odgovornost za moguće kvarove, gubitak audio-snimaka ili bilo kakvu štetu povezanu sa korišćenjem ovog softvera — koristite ga isključivo na sopstveni rizik.
