# ESP32 MicroPython Generator + Ollama

Desktop aplikacija koja iz opisa zadatka na hrvatskom jeziku generira MicroPython kod za ESP32 pomoću lokalnog jezičnog modela u Ollami. Generirani kod sprema se u `.py` datoteku i testira na pločici preko Thonnyja.

**Autor:** Saša Nikolaus  

## Ideja projekta

Korisnik opisuje željeno ponašanje uređaja, primjerice:

> Učitaj temperaturu i vlagu sa DHT22 svake dvije sekunde i blicni 200 ms LED na ESP32 GPIO02.

Aplikacija analizira opis, dodaje lokalni kontekst o senzorima i pinovima te šalje prompt lokalnom modelu. Rezultat je MicroPython datoteka, zadano `generated/main.py`.

Cilj je ubrzati prototipiranje senzorskih projekata i smanjiti ručno pisanje početnog koda, uz lokalno izvođenje modela.

## Mogućnosti

- Grafičko sučelje izrađeno u PySide6.
- Unos zadataka na hrvatskom jeziku.
- Prepoznavanje ključnih riječi za DHT22, DS18B20, LED, WiFi, GPIO i vremenske intervale.
- Dodavanje podataka o pinovima, napomena i MicroPython smjernica iz lokalne baze.
- Generiranje koda preko lokalnog Ollama API-ja (`/api/generate`).
- Odabir modela u polju **Ollama model**.
- Podesiva izlazna putanja, zadano `generated/main.py`.
- Rezervno generiranje preko modula `FallbackGenerator` ako Ollama ne vrati valjan odgovor.
- Testiranje generiranog koda na ESP32 pomoću Thonnyja.

## Potrebna oprema i softver

| Komponenta | Namjena |
| --- | --- |
| Python i pip | Pokretanje desktop aplikacije i instalacija ovisnosti |
| PySide6 >= 6.7.0 | Grafičko sučelje |
| Ollama | Lokalno pokretanje jezičnog modela |
| `qwen2.5-coder:7b` | Model korišten u primjeru pokretanja |
| Thonny | Pokretanje i spremanje MicroPython koda na ESP32 |
| ESP32 DevKit V1 i USB podatkovni kabel | Fizičko testiranje |
| MicroPython firmware na ESP32 | Izvođenje generiranog koda |
| DHT22 i spojne žice | Demonstracijsko mjerenje temperature i vlage |

Minimalna verzija Pythona i hardverski zahtjevi računala nisu navedeni u prezentaciji.

## Korištenje

1. U GUI unesi opis željenog zadatka.
2. U polju **Ollama model** odaberi preuzeti model, primjerice `qwen2.5-coder:7b`.
3. Postavi izlaznu putanju ili zadrži `generated/main.py`.
4. Pokreni generiranje koda.
5. Pregledaj dobiveni kod i provjeri GPIO pinove prema svojoj pločici i spoju.
6. Otvori datoteku u Thonnyju i testiraj je na ESP32.

## Arhitektura i struktura projekta

Obrada zahtjeva prolazi kroz GUI, `RequestParser`, `PromptBuilder` i `OllamaClient`, nakon čega se sprema MicroPython datoteka. `FallbackGenerator` pruža rezervni kod ako lokalna Ollama ne vrati valjan odgovor.

| Datoteka ili direktorij | Uloga |
| --- | --- |
| `main.py` | Ulazna točka aplikacije |
| `requirements.txt` | Python ovisnosti; u prezentaciji je naveden `PySide6>=6.7.0` |
| `app/gui.py` | Grafičko sučelje |
| `app/parser.py` | Prepoznavanje komponenti, pinova i intervala iz opisa |
| `app/database.py` | Lokalni podaci o senzorima, pinovima i MicroPython smjernicama |
| `app/prompt_builder.py` | Izrada prompta koji traži samo kod, bez Markdown ograda |
| `app/ollama_client.py` | Komunikacija s Ollamom, sastavljanje odgovora i spremanje `.py` datoteke |
| `app/fallback_generator.py` | Rezervno generiranje koda |
| `generated/main.py` | Zadana izlazna datoteka |

## Primjer: DHT22 i LED

### Spajanje

| DHT22 priključak | ESP32 priključak |
| --- | --- |
| VCC | 3.3 V |
| GND | GND |
| DATA | GPIO4 |

Demonstracijski LED izlaz koristi GPIO2 (`GPIO02`). Provjeri izvedbu LED-a i raspored pinova na svojoj pločici. Prema napomeni u prezentaciji, GPIO34–GPIO39 služe samo kao ulazi i ne koriste se za LED izlaz.

### Primjer koda

Sljedeći kostur preuzet je iz demonstracije u prezentaciji, uz uređeno uvlačenje:

```python
import time
import dht
from machine import Pin

sensor = dht.DHT22(Pin(4))
led = Pin(2, Pin.OUT)

while True:
    sensor.measure()
    print(sensor.temperature(), sensor.humidity())
    led.on()
    time.sleep_ms(200)
    led.off()
    time.sleep(2)
```

Očekivano ponašanje:

- Temperatura i vlaga ispisuju se na serijskom izlazu.
- LED svijetli 200 ms nakon svakog očitanja.
- Nakon gašenja LED-a program čeka dvije sekunde.

**Napomena o intervalu:** ovaj jednostavni primjer ima razmak između očitanja od približno 2,2 sekunde, uz vrijeme mjerenja i izvršavanja. Za točno periodičko očitanje svake dvije sekunde potrebno je prilagoditi raspoređivanje vremena. Ako DHT22 nije spojen ili očitanje ne uspije, ovaj kostur nema obradu greške.

## Testiranje u Thonnyju

1. Instaliraj MicroPython firmware na ESP32 ako već nije instaliran.
2. Spoji ESP32 USB podatkovnim kabelom.
3. U Thonnyju odaberi interpreter **MicroPython (ESP32)** i odgovarajući serijski port.
4. Otvori lokalnu datoteku `generated/main.py`.
5. Pokreni kod i provjeri serijski ispis i ponašanje LED-a.
6. Za samostalno pokretanje spremi kod na uređaj pod nazivom `main.py`.

## Provjere pri poteškoćama

| Poteškoća | Što provjeriti |
| --- | --- |
| Ollama ne vraća valjan odgovor | Je li servis pokrenut i odgovara li naziv modela preuzetom modelu; aplikacija tada koristi rezervni generator |
| Greška pri očitanju DHT22 | Napajanje, masu, DATA spoj na GPIO4 i podudaranje spoja s kodom |
| LED ne reagira | Stvarni LED pin pločice i odabrani izlaz u kodu |
| Thonny ne komunicira s pločicom | USB podatkovni kabel, odabrani port, interpreter i instalirani firmware |

