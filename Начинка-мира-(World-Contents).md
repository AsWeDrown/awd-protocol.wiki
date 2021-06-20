# Кодирование схемы мира в BMP

Редактирование мира выглядит как-то так.

![](https://blob.sx/bGpF)




## Void

### Tile ID: `0` — RGB: `#ffffff` — Handler: `VoidHandler`

Пустота. Не имеет физики и возможных взаимодействий.

**Текстура:** полностью прозрачная.

---




## (deprecated) ~~SubmarineBodyMetalContourFull~~

### Tile ID: `1` — RGB: `#000000` — Handler: `SolidHandler`

Твёрдый тайл (solid).

**Текстура:** металлический корпус подлодки; контур со всех сторон.

---




## (deprecated) ~~SubmarineBodyMetalContourTop~~

### Tile ID: `2` — RGB: `#4a4a4a` — Handler: `SolidHandler`

Твёрдый тайл (solid).

**Текстура:** металлический корпус подлодки; контур сверху.

---




## (deprecated) ~~SubmarineBodyMetalContourLeft~~

### Tile ID: `3` — RGB: `#636363` — Handler: `SolidHandler`

Твёрдый тайл (solid).

**Текстура:** металлический корпус подлодки; контур слева.

---




## (deprecated) ~~SubmarineBodyMetalContourBottom~~

### Tile ID: `4` — RGB: `#7e7e7e` — Handler: `SolidHandler`

Твёрдый тайл (solid).

**Текстура:** металлический корпус подлодки; контур снизу.

---




## (deprecated) ~~SubmarineBodyMetalContourRight~~

### Tile ID: `5` — RGB: `#9a9a9a` — Handler: `SolidHandler`

Твёрдый тайл (solid).

**Текстура:** металлический корпус подлодки; контур справа.

---




## SubmarineBodyMetalContourNone

### Tile ID: `6` — RGB: `#b5b5b5` — Handler: `SolidHandler`

Твёрдый тайл (solid).

**Текстура:** металлический корпус подлодки; без контура.

---




## StandardMetalLadder

### Tile ID: `7` — RGB: `#865e3a` — Handler: `LadderHandler`

Вертикальная лестница. Можно проходить насквозь. Можно использовать для перемещения по вертикали (карабкаться вверх).

**Текстура:** светлая металлическая лестница на фоне металлического фона подлодки *(SubmarineInsideMetal)*.

---




## BedLeft

### Tile ID: `8` — RGB: `#84659c` — Handler: `VoidHandler`

Койка (декорация).

**Текстура:** койка (левая её часть) на фоне металлического фона подлодки *(SubmarineInsideMetal)*.

---




## BedRight

### Tile ID: `9` — RGB: `#9a78b4` — Handler: `VoidHandler`

Койка (декорация).

**Текстура:** койка (правая её часть) на фоне металлического фона подлодки *(SubmarineInsideMetal)*.

---




## Glass

### Tile ID: `10` — RGB: `#acb4e2` — Handler: `VoidHandler`

Стекло (иллюминатор), через которое можно смотреть.

**Текстура:** частично прозрачная текстура стекла, вписанная во внутрь металлического фона подлодки *(SubmarineInsideMetal)*.

---




## SubmarineInsideMetal

### Tile ID: `11` — RGB: `#5e5e5e` — Handler: `VoidHandler`

Текстура фона в подлодке.

**Текстура:** фон подлодки (металлический корпус).

---




## Alarm

### Tile ID: `12` — RGB: `#d24a44` — Handler: `AlarmHandler`

Лампа сигнализации. Может мигать и издавать звуки сирены при определённых условиях.

**Текстура:** красная лампа, прикреплённая к потолку, на фоне металлического фона подлодки *(SubmarineInsideMetal)*.

---




## SwitchOn

### Tile ID: `13` — RGB: `#9ac561` — Handler: `SwitchHandler`

Рубильник, с которым можно взаимодействовать.

**Текстура:** рубильник (включенный) на фоне металлического фона подлодки *(SubmarineInsideMetal)*.

---




## SwitchOff

### Tile ID: `14` — RGB: `#6e8a47` — Handler: `SwitchHandler`

Рубильник, с которым можно взаимодействовать.

**Текстура:** рубильник (выключенный) на фоне металлического фона подлодки *(SubmarineInsideMetal)*.

---




## HatchClosed

### Tile ID: `15` — RGB: `#c9d95b` — Handler: `HatchClosedHandler`

Люк, с которым можно взаимодействовать. Нельзя пройти насквозь.

**Текстура:** металлический люк (закрытый) на фоне металлического фона подлодки *(SubmarineInsideMetal)*.

---




## HatchOpen

### Tile ID: `16` — RGB: `#d4d9b2` — Handler: `HatchOpenHandler`

Люк, с которым можно взаимодействовать. Можно пройти насквозь.

**Текстура:** металлический люк (открытый) на фоне металлического фона подлодки *(SubmarineInsideMetal)*.

---




## BoxLeft

### Tile ID: `17` — RGB: `#6a66aa` — Handler: `VoidHandler`

Ящик.

**Текстура:** закрытый ящик (левая его часть) на фоне металлического фона подлодки *(SubmarineInsideMetal)*.

---




## BoxRight

### Tile ID: `18` — RGB: `#a6a5c5` — Handler: `VoidHandler`

Ящик.

**Текстура:** закрытый ящик (правая его часть) на фоне металлического фона подлодки *(SubmarineInsideMetal)*.

---




## LockerStanding1

### Tile ID: `19` — RGB: `#ce93bf` — Handler: `SolidHandler`

Шкаф. Нельзя пройти.

**Текстура:** вертикальный металлический шкаф (1-ая его часть сверху) на фоне металлического фона подлодки *(SubmarineInsideMetal)*.

---




## LockerStanding2

### Tile ID: `20` — RGB: `#af85a4` — Handler: `SolidHandler`

Шкаф. Нельзя пройти.

**Текстура:** вертикальный металлический шкаф (2-ая его часть сверху) на фоне металлического фона подлодки *(SubmarineInsideMetal)*.

---




## LockerStanding3

### Tile ID: `21` — RGB: `#947e8e` — Handler: `SolidHandler`

Шкаф. Нельзя пройти.

**Текстура:** вертикальный металлический шкаф (3-ая его часть сверху) на фоне металлического фона подлодки *(SubmarineInsideMetal)*.

---





## LockerFallen1

### Tile ID: `22` — RGB: `#93cec8` — Handler: `VoidHandler`

Шкаф. Можно пройти.

**Текстура:** упавший вертикальный металлический шкаф (1-ая его часть слева) на фоне металлического фона подлодки *(SubmarineInsideMetal)*.

---




## LockerFallen2

### Tile ID: `23` — RGB: `#708986` — Handler: `VoidHandler`

Шкаф. Можно пройти.

**Текстура:** упавший вертикальный металлический шкаф (2-ая его часть слева) на фоне металлического фона подлодки *(SubmarineInsideMetal)*.

---





## LockerFallen3

### Tile ID: `24` — RGB: `#43746e` — Handler: `VoidHandler`

Шкаф. Можно пройти.

**Текстура:** упавший вертикальный металлический шкаф (3-ая его часть слева) на фоне металлического фона подлодки *(SubmarineInsideMetal)*.

---




## SubmarineBodyMetalContourNonePassable

### Tile ID: `25` — RGB: `#d2d2d2` — Handler: `VoidHandler`

Аналог *SubmarineBodyMetalContourNone*, но через него можно пройти. Костыль :(

**Текстура:** металлический корпус подлодки; без контура.

---




## FinalCaptainDoorTop

### Tile ID: `26` — RGB: `#51af9f` — Handler: `FinalCaptainDoorHandler`

Дверь в кабину управления, где сидит капитан. Открыть должны все игроки. В этом случае игра будет пройдена.

**Текстура:** тяжёлая металлическая дверь (верхняя её часть) на фоне металлического фона подлодки *(SubmarineInsideMetal)*.

---




## FinalCaptainDoorBottom

### Tile ID: `27` — RGB: `#8cbab6` — Handler: `FinalCaptainDoorHandler`

Дверь в кабину управления, где сидит капитан. Открыть должны все игроки. В этом случае игра будет пройдена.

**Текстура:** тяжёлая металлическая дверь (нижняя её часть) на фоне металлического фона подлодки *(SubmarineInsideMetal)*.

---




## FlagRU

### Tile ID: `28` — RGB: `#dcbf7a` — Handler: `VoidHandler`

Флаг России.

**Текстура:** флаг России на весь тайл (без рамок и прочего).

---




## DeadlyWater

### Tile ID: `29` — RGB: `#434a84` — Handler: `DeadlyWaterHandler`

Ужасно холодная вода. При прикосновении игрок мгновенно погибает.

**Текстура:** неанимированная, тёмная вода.

---




## PressurePlate

### Tile ID: `30` — RGB: `#ae6faa` — Handler: `VoidHandler`

Нажимная плита.

**Текстура:** серебристая нажимная плита на фоне металлического фона подлодки *(SubmarineInsideMetal)*.

---

