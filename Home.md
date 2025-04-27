Welcome to the S303DevelopersTeam wiki!
## 📋 READY (tareas que se pueden empezar YA)

- [ ] Create `Observer` interface
- [ ] Implement `TicketSale` class
- [ ] Implement `Certificate` class
- [ ] Implement `Room` class
- [ ] Implement `Puzzle` class
- [ ] Implement `Clue` class
- [ ] Implement `DecorationItem` class
- [ ] Create `AbstractFactory` interface
- [ ] Structure `EscapeRoomVirtual` class
- [ ] Write initial `schema.sql`

---

## 📋 BACKLOG (esperan a que se termine algo)

- [ ] Implement `Player` class (Depende de: Create `Observer`)
- [ ] Persist `Player` in MySQL (Depende de: Implement `Player`)
- [ ] Persist `TicketSale` in MySQL (Depende de: Implement `TicketSale`)
- [ ] Persist `Certificate` in MySQL (Depende de: Implement `Certificate`)
- [ ] Persist `Room` in MySQL (Depende de: Implement `Room`)
- [ ] Persist `Puzzle` in MySQL (Depende de: Implement `Puzzle`)
- [ ] Persist `Clue` in MySQL (Depende de: Implement `Clue`)
- [ ] Persist `DecorationItem` in MySQL (Depende de: Implement `DecorationItem`)
- [ ] Implement `Inventory` class (Depende de: Implement `Room`, `Clue` y `DecorationItem`)
- [ ] Implement `RoomFactoryEasy` (Depende de: Create `AbstractFactory`)
- [ ] Implement `RoomFactoryHard` (Depende de: Create `AbstractFactory`)
- [ ] Implement `sellTicket()` and `calculateTotalRevenue()` (Depende de: Structure `EscapeRoomVirtual`)

---

## 🔗 RELACIONES ENTRE TAREAS (visual)

Create Observer ↓ Implement Player ↓ Persist Player

Implement TicketSale → Persist TicketSale

Implement Certificate → Persist Certificate

Implement Room → Persist Room

Implement Puzzle → Persist Puzzle

Implement Clue → Persist Clue

Implement DecorationItem → Persist DecorationItem

[Implement Room] + [Implement Clue] + [Implement DecorationItem] ↓ Implement Inventory

Create AbstractFactory ↓ Implement RoomFactoryEasy and RoomFactoryHard

Structure EscapeRoomVirtual ↓ Implement sellTicket() and calculateTotalRevenue

Write schema.sql (paralelo)