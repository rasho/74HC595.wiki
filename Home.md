# ShiftRegisterMulti biblioteka

ShiftRegisterMulti je Arduino biblioteka koja olakšava upravljanje sa više 74HC595 shift registara. Omogućava istovremeno aktiviranje pinova na više registara, podržava podešavanje stanja izlaza, podešavanje načina rada pinova i očitavanje stanja ulaza.

## Instalacija

1. Preuzmite biblioteku kao ZIP arhivu sa GitHub-a.
2. U Arduino IDE-u idite na Sketch > Include Library > Add .ZIP Library.
3. Izaberite preuzetu ZIP arhivu biblioteke i kliknite na "Open".

## Uključivanje biblioteke

Da biste koristili biblioteku u svom kodu, dodajte liniju `#include <ShiftRegister74HC595.h>` na vrhu vašeg programa.

## Kreiranje objekta

Da biste koristili biblioteku, prvo je potrebno kreirati objekat `ShiftRegisterMulti`. Prilikom kreiranja objekta, morate proslediti parametre za pinove podataka, luka za zaključavanje i takta, broj registara i broj pinova po registru. Na primer:

```cpp
ShiftRegisterMulti shiftRegisters(dataPin, latchPin, clockPin, numRegisters, numPinsPerRegister);
```

## Metode

### `begin()`

Metoda `begin()` inicijalizuje pinove kao izlazne pinove. Pozovite ovu metodu pre korišćenja bilo koje druge metode biblioteke.

### `setOutput(registerIndex, pinIndex, state)`

Metoda `setOutput()` postavlja stanje izlaza određenog pina na željeno stanje (HIGH ili LOW). Parametri `registerIndex` i `pinIndex` definišu kojem registru i pinu pripada izlaz. Parametar `state` je željeno stanje izlaza (true za HIGH, false za LOW).

```cpp
shiftRegisters.setOutput(registerIndex, pinIndex, state);
```

### `setAllOutputs(state)`

Metoda `setAllOutputs()` postavlja stanje svih izlaza na željeno stanje (HIGH ili LOW). Parametar `state` je željeno stanje izlaza (true za HIGH, false za LOW).

```cpp
shiftRegisters.setAllOutputs(state);
```

### `setAllOutputsLow()`

Metoda `setAllOutputsLow()` postavlja stanje svih izlaza na LOW (isključeno).

```cpp
shiftRegisters.setAllOutputsLow();
```

### `setAllOutputsHigh()`

Metoda `setAllOutputsHigh()` postavlja stanje svih izlaza na HIGH (uključeno).

```cpp
shiftRegisters.setAllOutputsHigh();
```

### `setClockFrequency(frequency)`

Metoda `set

ClockFrequency()` podešava frekvenciju takta shift registara. Parametar `frequency` je željena frekvencija takta u hercima.

```cpp
shiftRegisters.setClockFrequency(frequency);
```

### `getInputState(registerIndex, pinIndex)`

Metoda `getInputState()` vraća trenutno stanje ulaza određenog pina. Parametri `registerIndex` i `pinIndex` definišu kojem registru i pinu pripada ulaz. Metoda vraća true ako je ulaz HIGH ili false ako je LOW.

```cpp
bool state = shiftRegisters.getInputState(registerIndex, pinIndex);
```

### `updateRegisters()`

Metoda `updateRegisters()` ažurira stanje registara i primenjuje promene na izlazima. Ova metoda se obično poziva nakon podešavanja stanja izlaza.

```cpp
shiftRegisters.updateRegisters();
```

### `setPinMode(registerIndex, pinIndex, pinMode)`

Metoda `setPinMode()` postavlja način rada određenog pina. Parametri `registerIndex` i `pinIndex` definišu kojem registru i pinu pripada pinMode. Parametar `pinMode` može biti INPUT, OUTPUT ili INPUT_PULLUP.

```cpp
shiftRegisters.setPinMode(registerIndex, pinIndex, pinMode);
```

### `getPinMode(registerIndex, pinIndex)`

Metoda `getPinMode()` vraća trenutni način rada određenog pina. Parametri `registerIndex` i `pinIndex` definišu kojem registru i pinu pripada pinMode. Metoda vraća vrednost INPUT, OUTPUT ili INPUT_PULLUP.

```cpp
int pinMode = shiftRegisters.getPinMode(registerIndex, pinIndex);
```

### `setOutputHoldTime(holdTime)`

Metoda `setOutputHoldTime()` postavlja vreme zadržavanja stanja izlaza nakon ažuriranja registara. Parametar `holdTime` je vreme u mikrosekundama.

```cpp
shiftRegisters.setOutputHoldTime(holdTime);
```

### `getOutputHoldTime()`

Metoda `getOutputHoldTime()` vraća trenutno podešeno vreme zadržavanja stanja izlaza.

```cpp
int holdTime = shiftRegisters.getOutputHoldTime();
```

### `readInputStates(inputStates)`

Metoda `readInputStates()` očitava trenutno stanje svih ulaza i smešta ga u niz `inputStates`. Parametar `inputStates` je pokazivač na niz boolean vrednosti gde će se sačuvati stanja ulaza.

```cpp
bool inputStates[numRegisters * numPinsPerRegister];
shiftRegisters.readInputStates(inputStates);
```

### `setClockDivision(clockDivision)`

Metoda `setClockDivision()` postavlja deljenje takta. Parametar `clockDivision` je faktor deljenja takta.

```cpp
shiftRegisters.setClockDivision(clockDivision);
```

### `getClockDivision()`

Metoda `getClockDivision()` vraća trenutno podešeno deljenje takta.

```cpp
int clockDivision = shiftRegisters.getClockDivision();
```

## Primer

Ovde je jednostavan primer koji demonstrira korišćenje biblioteke:



```cpp
#include <ShiftRegister74HC595.h>

const int dataPin = 2;
const int latchPin = 3;
const int clockPin = 4;
const int numRegisters = 2;
const int numPinsPerRegister = 8;

ShiftRegisterMulti shiftRegisters(dataPin, latchPin, clockPin, numRegisters, numPinsPerRegister);

void setup() {
  shiftRegisters.begin();
}

void loop() {
  // Uključivanje pinova 1 i 8 na prvom i drugom registru
  shiftRegisters.setOutput(0, 0, HIGH);
  shiftRegisters.setOutput(1, 7, HIGH);

  // Ostatak koda...
}
```

Molimo vas da obratite pažnju na podešavanje vrednosti `dataPin`, `latchPin`, `clockPin`, `numRegisters` i `numPinsPerRegister` u skladu sa vašom konfiguracijom.

Napomena: Ovo je samo osnovni primer, a biblioteka ima mnogo više funkcionalnosti koje možete istražiti.

## Podrška i povratne informacije

Ako imate bilo kakva pitanja, problema ili predloge za poboljšanje biblioteke, slobodno otvorite problem na GitHub stranici projekta.
