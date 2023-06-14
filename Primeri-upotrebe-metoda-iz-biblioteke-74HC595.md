Pojedinačni primeri za svaku metodu iz biblioteke [74HC595](https://github.com/rasho/74HC595), zajedno sa objašnjenjem:

### `setOutput(registerIndex, pinIndex, state)`

Ova metoda postavlja izlazno stanje određenog pina na određenom registru.

```cpp
shiftRegisters.setOutput(0, 1, HIGH);
```

U ovom primeru, izlazni pin sa indeksom 1 na prvom registru će se postaviti na HIGH (uključeno) stanje.

### `setAllOutputs(state)`

Ova metoda postavlja izlazno stanje svih pinova na svim registrima na istu vrednost.

```cpp
shiftRegisters.setAllOutputs(HIGH);
```

U ovom primeru, svi pinovi će se postaviti na HIGH (uključeno) stanje.

### `setAllOutputsLow()`

Ova metoda postavlja izlazno stanje svih pinova na svim registrima na LOW (isključeno) stanje.

```cpp
shiftRegisters.setAllOutputsLow();
```

U ovom primeru, svi pinovi će se postaviti na LOW (isključeno) stanje.

### `setAllOutputsHigh()`

Ova metoda postavlja izlazno stanje svih pinova na svim registrima na HIGH (uključeno) stanje.

```cpp
shiftRegisters.setAllOutputsHigh();
```

U ovom primeru, svi pinovi će se postaviti na HIGH (uključeno) stanje.

### `setClockFrequency(frequency)`

Ova metoda postavlja frekvenciju takta za shift registre.

```cpp
shiftRegisters.setClockFrequency(100000);
```

U ovom primeru, frekvencija takta će se postaviti na 100.000 Hz.

### `getInputState(registerIndex, pinIndex)`

Ova metoda vraća trenutno stanje ulaznog pina na određenom registru.

```cpp
bool inputState = shiftRegisters.getInputState(0, 2);
```

U ovom primeru, dobijeno stanje ulaznog pina sa indeksom 2 na prvom registru će biti dodeljeno promenljivoj `inputState`.

### `updateRegisters()`

Ova metoda ažurira stanje registara i prenosi podatke na izlazne pinove.

```cpp
shiftRegisters.updateRegisters();
```

U ovom primeru, stanje registara će se ažurirati i preneti na izlazne pinove.

### `setPinMode(registerIndex, pinIndex, pinMode)`

Ova metoda postavlja režim rada određenog pina na određenom registru.

```cpp
shiftRegisters.setPinMode(1, 5, OUTPUT);
```

U ovom primeru, režim rada pina sa indeksom 5 na drugom registru će se postaviti na OUTPUT (izlazni) režim.

### `getPinMode(registerIndex, pinIndex)`

Ova metoda vraća trenutno podešen režim rada određenog pina na određenom registru.

```cpp
int pinMode =

 shiftRegisters.getPinMode(1, 5);
```

U ovom primeru, dobijeni režim rada pina sa indeksom 5 na drugom registru će biti dodeljen promenljivoj `pinMode`.

### `setOutputHoldTime(holdTime)`

Ova metoda postavlja vreme zadržavanja izlaznog stanja pre nego što se registri ažuriraju.

```cpp
shiftRegisters.setOutputHoldTime(10);
```

U ovom primeru, vreme zadržavanja izlaznog stanja će se postaviti na 10 milisekundi.

### `getOutputHoldTime()`

Ova metoda vraća trenutno podešeno vreme zadržavanja izlaznog stanja.

```cpp
int holdTime = shiftRegisters.getOutputHoldTime();
```

U ovom primeru, dobijeno vreme zadržavanja izlaznog stanja će biti dodeljeno promenljivoj `holdTime`.

### `readInputStates(inputStates)`

Ova metoda očitava stanje svih ulaznih pinova i smešta ih u niz `inputStates`.

```cpp
bool inputStates[numRegisters * numPinsPerRegister];
shiftRegisters.readInputStates(inputStates);
```

U ovom primeru, stanje svih ulaznih pinova će biti očitano i smešteno u niz `inputStates`. Svaki element niza će predstavljati stanje jednog ulaznog pina.

Ovi primeri ilustruju upotrebu svake metode u biblioteci ShiftRegisterMulti. Možete eksperimentisati sa njima i prilagoditi kod prema svojim potrebama.