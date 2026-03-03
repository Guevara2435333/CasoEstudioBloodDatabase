# Guía para entender este proyecto de C++ desde cero

## 1) ¿Qué es este proyecto?

Este programa es una **aplicación de consola** para gestionar una base de datos simple de donantes de sangre.

Permite:
- Registrar un donante.
- Buscar donantes por departamento, dirección y tipo de sangre.
- Eliminar un donante por nombre.

La información se guarda en un archivo de texto llamado `data.txt`.

---

## 2) Estructura de archivos (visión general)

- `main.cpp`: punto de entrada del programa y menú principal.
- `BloodDatabase.h`: declaración de la clase `BloodDatabase`.
- `BloodDatabase.cpp`: implementación de la lógica de base de datos (registro, búsqueda, eliminación, archivo).
- `Donor.h`: declaración de la clase `Donor`.
- `Donor.cpp`: implementación de utilidades de `Donor` (parseo y trim).
- `data.txt`: “base de datos” persistente en formato de texto con campos separados por comas.

---

## 3) Conceptos de C++ que aparecen aquí (explicados fácil)

### a) `#include`
Sirve para incluir librerías o archivos de cabecera.
Ejemplo:
- `#include <iostream>` para imprimir/leer por consola.
- `#include "BloodDatabase.h"` para usar tu propia clase.

### b) Clase (`class`)
Una clase es un “molde” para crear objetos.
- `Donor` representa un donante.
- `BloodDatabase` representa el sistema que maneja muchos donantes.

### c) Métodos
Son funciones dentro de una clase.
Ejemplo: `writeDataToFile()` guarda datos en archivo.

### d) `public` y `private`
- `public`: accesible desde afuera de la clase.
- `private`: solo desde dentro de la clase.

### e) `std::vector<Donor>`
Es una lista dinámica de objetos `Donor`.

### f) Entrada/salida
- `std::cin` para leer.
- `std::cout` para mostrar.
- `std::getline` para leer líneas completas (incluye espacios).

### g) Archivos
- `std::ifstream`: leer archivo.
- `std::ofstream`: escribir archivo.

---

## 4) Flujo completo del programa

1. Arranca en `main()`.
2. Muestra menú en bucle infinito (`while (true)`).
3. Lee opción del usuario.
4. Según opción:
   - **1**: captura datos del donante y guarda en archivo.
   - **2**: pide filtros y busca en `data.txt`.
   - **3**: pide nombre y elimina con archivo temporal.
   - **4**: termina el programa.

---

## 5) Archivo por archivo

## 5.1 `main.cpp`

Responsabilidad: **controlar el menú principal**.

Puntos clave:
- Crea un objeto `BloodDatabase database;`.
- Lee `choice` (la opción del menú).
- Llama métodos de `database` según la opción.
- Usa `std::cin.ignore(...)` para limpiar el buffer y evitar errores de lectura después de usar `>>`.

Idea importante: `main.cpp` no hace la lógica de datos; delega en `BloodDatabase`.

---

## 5.2 `Donor.h` y `Donor.cpp`

Responsabilidad: **representar un donante y convertir una línea del archivo a objeto**.

Atributos de `Donor`:
- `donorId` (int)
- `district` (int)
- `number` (int)
- `name` (string)
- `address` (string)
- `bloodType` (string)

Métodos clave:
- `parseLine(const std::string& line)`:
  - Recibe una línea tipo:
    `1307042, Victor, calle, 3, a+, 30021212`
  - La separa por comas con `std::getline(ss, token, ',')`.
  - Limpia espacios con `trim`.
  - Convierte campos numéricos con `std::stoi`.
  - Retorna un objeto `Donor` completo.

- `trim(...)`:
  - Quita espacios al inicio y al final del texto.

---

## 5.3 `BloodDatabase.h` y `BloodDatabase.cpp`

Responsabilidad: **toda la lógica del sistema**.

### Variables privadas
- `fileName = "data.txt"`: archivo persistente.
- `std::vector<Donor> donors`: almacenamiento temporal en memoria.

### Métodos más importantes

#### `getValidatedInput(prompt)`
- Pide un valor por consola.
- Verifica que todos los caracteres sean dígitos (`std::all_of(..., ::isdigit)`).
- Si no es válido, muestra error y vuelve a pedir.

#### `getDonorDetails()`
- Solicita todos los campos de un donante.
- Usa `getValidatedInput` para valores numéricos.
- Agrega el donante al vector `donors`.

#### `writeDataToFile()`
- Abre `data.txt` en modo append (`std::ios::app`).
- Toma `donors.back()` (último donante registrado).
- Lo escribe en una línea separada por comas.

#### `searchAndDisplay() const`
- Pide filtros: departamento, dirección (opcional), tipo de sangre (opcional).
- Lee todo `data.txt` línea por línea.
- Convierte cada línea a `Donor` con `Donor::parseLine`.
- Filtra por:
  - `d.district == provinceName`
  - dirección contiene texto (si filtro no vacío)
  - tipo de sangre exacto (si filtro no vacío)
- Muestra resultados o mensaje de “no encontrado”.

#### `deleteDonor(const std::string& donorName)`
- Abre `data.txt` para leer y `temp.txt` para escribir.
- Recorre cada registro:
  - Si el nombre coincide, pide confirmación.
  - Si confirmas (`s`), **omite** escribirlo (queda eliminado).
  - Si no confirmas, se vuelve a escribir en `temp.txt`.
- Al final:
  - borra `data.txt`
  - renombra `temp.txt` a `data.txt`

Este patrón es típico cuando “editar en sitio” no es práctico: se reconstruye el archivo.

---

## 6) Formato de datos en `data.txt`

Cada línea representa 1 donante:

`donorId, name, address, district, bloodType, number`

Ejemplo real del repo:

`1307042,    Victor,    calle,    3,    a+,    30021212`

Notas:
- Hay espacios extra después de comas, pero `trim` los limpia.
- `district` es número (1..7 según menú), aunque en el archivo hay valores como `0` o `2`.

---

## 7) Posibles errores o detalles a tener en cuenta (nivel principiante)

- `clearConsole()` en Linux/macOS no limpia porque `system("clear")` está comentado.
- En `waitForKeyPress()`, combinar `ignore()` y `get()` puede comportarse distinto según entradas previas.
- `bloodType` no se normaliza (ej: `A+` vs `a+` se consideran diferentes).
- `number` está en `int`; para teléfonos puede ser mejor `std::string`.
- `deleteDonor` elimina por nombre exacto; si hay dos personas con mismo nombre, te preguntará por cada coincidencia.

---

## 8) ¿Cómo compilar y ejecutar?

Desde la raíz del proyecto:

```bash
g++ -std=c++17 -Wall -Wextra -pedantic main.cpp BloodDatabase.cpp Donor.cpp -o blooddb
./blooddb
```

---

## 9) Mini diccionario rápido C++ de este proyecto

- `const`: no se puede modificar.
- `static` (método): pertenece a la clase, no a una instancia particular.
- `std::string::npos`: valor especial que significa “no encontrado”.
- `std::stoi`: string → int.
- `while (std::getline(inFile, line))`: lee archivo línea por línea.

---

## 10) Ruta sugerida para estudiarlo sin abrumarte

1. Entender `main.cpp` (menú y llamadas).
2. Entender atributos de `Donor`.
3. Entender `parseLine` y `trim`.
4. Entender `getDonorDetails` + `writeDataToFile`.
5. Entender `searchAndDisplay`.
6. Entender `deleteDonor` (archivo temporal).

Si haces eso, ya entiendes casi todo el programa.

---

## 11) Ejercicio recomendado para practicar

Intenta estos cambios en este orden:
1. Mostrar nombres de departamento en vez de número al buscar.
2. Hacer búsqueda de tipo de sangre sin distinguir mayúsculas/minúsculas.
3. Validar que `district` esté entre 1 y 7.
4. Agregar opción “listar todos los donantes”.

Con esos ejercicios vas a practicar lectura, validación, strings y archivos.
