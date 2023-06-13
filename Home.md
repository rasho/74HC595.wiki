## ShiftRegister74HC595 Arduino biblioteka

**ShiftRegister74HC595** je Arduino biblioteka koja omogućava upravljanje multipleksiranim izlazima koristeći 74HC595 shift registre. Ova biblioteka olakšava kontrolu više registara sa samo tri Arduino pinova.

### Instalacija

1. Preuzmite najnoviju verziju biblioteke sa [ShiftRegister74HC595 GitHub stranice](https://github.com/rasho/74HC595).
2. Otvorite Arduino IDE.
3. Izaberite "Sketch" -> "Include Library" -> "Add .ZIP Library".
4. Pronađite preuzetu ShiftRegister74HC595 biblioteku i odaberite je.
5. Biblioteka će se automatski instalirati i biće spremna za upotrebu.

### Uputstvo za korišćenje

1. Uključite biblioteku u svoj Arduino projekat:

```cpp
#include <ShiftRegister74HC595.h>
```

2. Kreirajte instancu klase `ShiftRegister74HC595`:

```cpp
ShiftRegister74HC595 shiftRegister(dataPin, latchPin, clockPin, numRegisters);
```

   Gde:
   - `dataPin`, `latchPin` i `clockPin` su brojevi pinova koje ste povezali sa odgovarajućim pinovima 74HC595 shift registra.
   - `numRegisters` je broj shift registara koje koristite.

3. Postavite izlaze na shift registru koristeći metodu `setOutput`:

```cpp
shiftRegister.setOutput(registerIndex, pin, value);
```

   Gde:
   - `registerIndex` je indeks registra (počevši od 0) na kojem se nalazi pin koji želite da postavite.
   - `pin` je broj pina (0-7) na odabranom registru.
   - `value` je vrednost koju želite da postavite na odabrani pin (HIGH ili LOW).

4. Ažurirajte registre kako biste primenili promene koristeći metodu `updateRegisters`:

```cpp
shiftRegister.updateRegisters();
```

5. Možete koristiti dodatne funkcije za efekte kao što su `blinkEffect`, `fadeEffect`, `pulseEffect`, `randomBlinkEffect`, `waveEffect`, `fadingTrailEffect`, `sparkleEffect` i `runningLightsEffect` za postizanje različitih vizuelnih efekata na registru.

### Primer koda

```cpp
#include <ShiftRegister74HC595.h>

#define DATA_PIN 2
#define LATCH_PIN 3
#define CLOCK_PIN 4
#define NUM_REGISTERS 3

ShiftRegister74HC595 shiftRegister(DATA_PIN, LATCH_PIN, CLOCK_PIN, NUM_REGISTERS);

void setup() {
  // Postavite pinove kao izlaze
  pinMode(DATA_PIN, OUTPUT);
  pinMode(LATCH_PIN, OUTPUT);
  pinMode(CLOCK_PIN, OUTPUT);
}

void loop() {
  // Uključi pin 1 na prvom registru
  shiftRegister.setOutput(0, 1, HIGH);
  shiftRegister.updateRegisters();
  
  // Uključi pin 7 na drugom registru
  shiftRegister.setOutput(1, 7, HIGH);
  shiftRegister.updateRegisters();
  
  // Uključi pin 2 na trećem registru
  shiftRegister.setOutput(2, 2, HIGH);
  shiftRegister.updateRegisters();
  
  delay(1000);
  
  // Isključi sve pinove
  shiftRegister.clearRegisters();
  shiftRegister.updateRegisters();
  
  delay(1000);
}
```

### Primeri koristenja efekata

1. Blink efekat na prvom registru, pinu 1:
```cpp
#include <ShiftRegister74HC595.h>

const int dataPin = 2;
const int latchPin = 3;
const int clockPin = 4;

ShiftRegister74HC595 sr(dataPin, latchPin, clockPin, 1);

void setup() {
  sr.clearRegisters();
  sr.updateRegisters();
}

void loop() {
  sr.blinkEffect(0, 1, 500);
  delay(1000);
}
```

2. Fade efekat na drugom registru, pinu 7:
```cpp
#include <ShiftRegister74HC595.h>

const int dataPin = 2;
const int latchPin = 3;
const int clockPin = 4;

ShiftRegister74HC595 sr(dataPin, latchPin, clockPin, 1);

void setup() {
  sr.clearRegisters();
  sr.updateRegisters();
}

void loop() {
  sr.fadeEffect(0, 7, 2000);
  delay(1000);
}
```

3. Pulse efekat na trećem registru, pinu 2:
```cpp
#include <ShiftRegister74HC595.h>

const int dataPin = 2;
const int latchPin = 3;
const int clockPin = 4;

ShiftRegister74HC595 sr(dataPin, latchPin, clockPin, 1);

void setup() {
  sr.clearRegisters();
  sr.updateRegisters();
}

void loop() {
  sr.pulseEffect(0, 2, 1500);
  delay(1000);
}
```

4. Random blink efekat na svim registrima, pinu 3:
```cpp
#include <ShiftRegister74HC595.h>

const int dataPin = 2;
const int latchPin = 3;
const int clockPin = 4;

ShiftRegister74HC595 sr(dataPin, latchPin, clockPin, 3);

void setup() {
  sr.clearRegisters();
  sr.updateRegisters();
}

void loop() {
  sr.randomBlinkEffect(0, 3, 300);
  delay(1000);
}
```

5. Wave efekat preko svih pinova:
```cpp
#include <ShiftRegister74HC595.h>

const int dataPin = 2;
const int latchPin = 3;
const int clockPin = 4;

ShiftRegister74HC595 sr(dataPin, latchPin, clockPin, 3);

void setup() {
  sr.clearRegisters();
  sr.updateRegisters();
}

void loop() {
  sr.waveEffect(3000, 100);
  delay(1000);
}
```

**Napomena:** Uverite se da su shift registeri pravilno povezani sa odgovarajućim pinovima na Arduino ploči pre izvršavanja ovih primera.

### Autor

ShiftRegister74HC595 biblioteka je razvijena od strane [Radenka Bogdanovića](https://github.com/rasho/).

### Doprinos

Ako želite da doprinesete razvoju ShiftRegister74HC595 biblioteke, slobodno kreirajte *pull request* ili otvorite *issue* na [ShiftRegister74HC595 GitHub stranici](https://github.com/rasho/74HC595). Svi doprinosi su dobrodošli!