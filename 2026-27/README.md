# Sistemes Digitals — Curs 2026-27

- [Projecte Sistemes Combinacionals: ALU de 3 bits](#projecte-sistemes-combinacionals--alu-de-3-bits)
- [Projecte Sistemes Seqüencials: Rellotge d'escacs](#projecte-sistemes-seqüencials--rellotge-descacs)

---

## Projecte Sistemes Combinacionals — ALU de 3 bits

<img alt="Circuit de nivell superior de l'ALU de 3 bits" src="Projecte%20-%20Sistemes%20Combinacionals/solucio.png" />

📁 [`Projecte - Sistemes Combinacionals/`](Projecte%20-%20Sistemes%20Combinacionals/)

### Descripció
**Unitat Aritmètico-Lògica (ALU)** per a dos operands de 3 bits en **complement a 2 (C2)**. Un codi de control de 2 bits selecciona l'operació. La sortida és un resultat de 3 bits més un bit d'**overflow**.

### Operacions
| c1 c0 | Operació | Resultat |
|-------|----------|----------|
| `00` | Canvi de signe | R = −A (C2) |
| `01` | Suma | R = A + B (C2) |
| `10` | Resta | R = A − B (C2) |
| `11` | Transformació C2 → SM | R = A en Signe i Magnitud |

`overflow` val 1 quan la suma o la resta surten de rang, o quan el resultat de la transformació no es pot representar amb la sortida.

### Entrades
| Senyal | Descripció |
|--------|------------|
| `a2 a1 a0` | Operand A (C2) |
| `b2 b1 b0` | Operand B (C2) |
| `c1 c0` | Selecció de l'operació |

### Sortides
| Senyal | Descripció |
|--------|------------|
| `r2 r1 r0` | Resultat |
| `overflow` | Sobreeiximent (també es mostra en un LED) |

Displays de 7 segments (valor i signe): **A** / **sA**, **B** / **sB**, **R** / **sR**.

### Subcircuits
| Fitxer | Funció |
|--------|--------|
| `HA`, `FA` | Semisumador i sumador complet |
| `CanviSigneA(C2)` | −A en C2 |
| `SumadorC2(A+B)` | Suma en C2 amb detecció d'overflow |
| `RestadorC2(A+(-B))` | Resta com a A + (−B) |
| `TransformarAC2toASM` | Conversió de C2 a SM |
| `MUX2:1`, `MUX4:1`, `MUX16:1`, `MUXV4:1`, `MUXV4:2`, `MUXV16:8`, `MUXVFinal`, `MUXC2SM` | Multiplexors per seleccionar el resultat i la representació |
| `ALU` | Unitat aritmètico-lògica |
| `showDisplay`, `showDisplayC2`, `showDisplaySM` | Decodificadors dels displays |
| **`solucio`** | Circuit de nivell superior |

### Restriccions
- Només portes lògiques. De la llibreria de Digital només es poden fer servir **els displays i els LEDs**.
- Noms de les entrades i sortides **en minúscules**. Només els displays van en majúscules.
- Disseny modular amb subcircuits i tests obligatoris.

---

## Projecte Sistemes Seqüencials — Rellotge d'escacs

<img alt="Circuit de nivell superior del rellotge d'escacs" src="Projecte%20-%20Sistemes%20Sequencials/solucio.jpg" />

📁 [`Projecte - Sistemes Sequencials/`](Projecte%20-%20Sistemes%20Sequencials/)

### Descripció
**Rellotge digital per a partides ràpides d'escacs**, amb dos comptadors independents (un per jugador) dels quals només n'hi pot haver un en marxa. Implementat amb **màquines d'estats factoritzades** i **flip-flops JK**.

### Funcionament
- Cada jugador comença amb **7 minuts**, que baixen fins a **0** (1 segon de simulació = 1 minut de joc).
- Comencen les **blanques**. A l'inici els dos comptadors mostren 7 i el rellotge està aturat.
- Només baixa el temps del jugador que té el torn. En prémer el seu polsador, el torn passa al contrari.
- **Pausa**: cap comptador baixa i no es pot canviar de torn.
- Si un comptador arriba a **0**, la partida acaba: els comptadors queden bloquejats, s'encén `FINAL` i s'apaguen `JB` i `JN`.
- **Reinici** en qualsevol moment: tots dos comptadors tornen a 7, rellotge aturat i torn de les blanques.

### Entrades
| Polsador | Descripció |
|----------|------------|
| `BLANQUES` | Acaba el torn de les blanques (només si estan en marxa i tenen el torn) |
| `NEGRES` | Acaba el torn de les negres (només si estan en marxa i tenen el torn) |
| `INICIPAUSA` | Inicia, pausa o reprèn el rellotge |
| `REINICI` | Restableix les condicions inicials |

### Sortides
| Senyal | Descripció |
|--------|------------|
| Displays de 7 segments | Temps restant de cada jugador (7–0) |
| `JB` / `JN` | LED de torn de les blanques / negres |
| `FINAL` | LED de partida acabada |

### Disseny
El problema es factoritza en **una màquina de torns** i **dos comptadors** idèntics. Totes dues són **màquines de Moore**: les sortides només depenen de l'estat. Rellotge amb període d'**1 segon**.

- **Entrades codificades** (`COD_Entrades`): `X2` = `REINICI`, i `X1 X0` codifica la resta de polsadors:

  | X1 X0 | Acció |
  |-------|-------|
  | `00` | cap polsador |
  | `01` | BLANQUES |
  | `10` | NEGRES |
  | `11` | INICIPAUSA |

  Les combinacions `101`, `110` i `111` (REINICI amb un altre polsador) són *don't care*.

- **Màquina de torns** (`Turnos`, 2 flip-flops JK, `Q1 Q0`):

  | Q1 Q0 | Estat | LED |
  |-------|-------|-----|
  | `00` | **PB**: pausa blanques (estat inicial) | JB |
  | `01` | **B**: juga blanques | JB |
  | `10` | **N**: juguen negres | JN |
  | `11` | **PN**: pausa negres | JN |

  <img alt="Diagrama d'estats de la màquina de torns" src="Projecte%20-%20Sistemes%20Sequencials/Diagrama%20Turnos.jpg" />

- **Comptador** (`Contador`, 3 flip-flops JK): l'estat `000` és el 7 i el `111` és el 0. Es controla amb `Y1 Y0`:

  | Y1 Y0 | Acció |
  |-------|-------|
  | `00` | mantenir |
  | `01` | descomptar (es queda a 0 quan hi arriba) |
  | `10` | carregar 7 (reinici) |
  | `11` | *don't care* |

  Internament funciona com un comptador ascendent, però el display mostra el valor descendent (7 → 0).

  <img alt="Diagrama d'estats del comptador" src="Projecte%20-%20Sistemes%20Sequencials/Diagrama%20Contador.jpg" />

- **Control dels comptadors** (`ControlCont`): a partir de l'estat de torns i de `REINICI` genera `Y1 Y0` per a cada comptador (només descompta el del jugador en marxa).
- **Bloqueig final** (`BloqFinal`): quan algun comptador arriba a 0, anul·la `X1 X0` i només deixa passar `REINICI`.

Les taules de transicions, codificacions i entrades dels flip-flops són a `Practica Final Sistemas Secuenciales.ods` (i la còpia `.xlsx`).

### Subcircuits
| Fitxer | Funció |
|--------|--------|
| `COD_Entrades` | Codifica els 4 polsadors en `X2 X1 X0` |
| `BloqFinal` | Bloqueja els polsadors quan la partida ha acabat |
| `Turnos` | Màquina d'estats del torn i de la pausa |
| `ControlCont` | Senyals de control `Y1 Y0` de cada comptador |
| `Contador` | Comptador descendent 7 → 0 amb senyal `Final` |
| `COD_Display` | Decodificador del display de 7 segments |
| `COD_LedsTurno` | LEDs `JB` / `JN`, apagats en acabar la partida |
| `main` | Interconnexió de tots els blocs |
| **`solucio`** | Circuit de nivell superior (polsadors, displays i LEDs) |

### Restriccions
- Només portes lògiques i flip-flops **JK**. Els polsadors han de ser components **Pulsador** amb els noms exactes de l'enunciat.
- Mínim nombre d'estats i de variables, amb màquines d'estats factoritzades.
- Disseny modular amb subcircuits i tests obligatoris.
