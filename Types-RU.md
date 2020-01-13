# cpp-types

**cpp-types** - свободная библиотека реализующая и эмулирущая числовые типы данных языков [C/C++](https://en.wikipedia.org/wiki/C%2B%2B) в JavaScript, распростроняемая под лицензией [MIT](https://ru.wikipedia.org/wiki/%D0%9B%D0%B8%D1%86%D0%B5%D0%BD%D0%B7%D0%B8%D1%8F_MIT). Это может потребоваться если необходим более точный контроль значений или при эмуляции низкоуровневых процессов. Библиотека включает в себя следущие целочисленные типы данных:

* **Char** [ 0..255 ]
* **ShortInt** [ -32768..32767 ]
* **UnsignedShortInt** [ 0..65535 ]
* **Int** [ -2141483648..2147483647 ]
* **UnsignedInt** [ 0..4294967295 ],

а так же следущие типы данных с плавающей запятой:

* **Float** [ -2147483648..2147483647 ]
* **LongFloat** [ -9223372036854775808..9223372036854775807 ]

Типы данных в библиотеке представлены в виде классов и могут быть созданы посредством вызова кноструктора с операором _new_ c переданным примитивным значением типа number. При этом если переданное значение будет привышено будет брошено исключение. Так же исключение будет брошено при попытке создать целочисленный тип данных из числа с плавающей запятой.

```javascript
try {
    const int = new Int(512);
} catch (error) {
    console.error(error);
}
```

## Архитектура

Все типы данных из библиотеки наследуются от абстрактного класса AbstractIntType который реализует основные методы объектов и реализует интерфейс INumberType наследуемый от интрфейса примитива Number. Абстрактный класс в случае необходимости вызывает нативные методы Number.

```javascript
interface INumberType extends Number {
  _typeName: string;
  value: number;
  range: [number, number];

  valueOf(): number;
  toString(): string;

  // ---Mathematics---

  add(term: INumberType | number): AbstractIntType;
  subtract(subtrahend: INumberType | number): AbstractIntType;
  multiply(multiplier: INumberType | number): AbstractIntType;
  devide(devider: INumberType | number): Float;
  mod(devider: INumberType | number): AbstractIntType;
  pow(exponent: INumberType | number): AbstractIntType;

  // ---Increments/Dicrements---

  inc(): AbstractIntType;
  dec(): AbstractIntType;

  // ---Shifts---

  shiftLeft(posCount: number): AbstractIntType;
  shiftRight(posCount: number): AbstractIntType;

  // ---Binary---

  binOr(arg: INumberType | number): AbstractIntType;
  binAnd(arg: INumberType | number): AbstractIntType;
  binNot(): AbstractIntType;
  xor(arg: INumberType | number): AbstractIntType;

  // ---Logic---

  or(arg: INumberType | number): AbstractIntType;
  and(arg: INumberType | number): AbstractIntType;
  not(): boolean;

  // ---Equality---

  equal(exponent: INumberType | number): boolean;
  tEqual(exponent: INumberType | number): boolean;
  notEqual(exponent: INumberType | number): boolean;
  tNotEqual(exponent: INumberType | number): boolean;

  more(arg: INumberType | number): boolean;
  moreOrEqual(arg: INumberType | number): boolean;

  less(arg: INumberType | number): boolean;
  lessOrEqual(arg: INumberType | number): boolean;
}
```

Объекты реализуют большинство нативных операторов языка JavaScript, а так же метод _valueOf()_ что позволяет использовать объект при необходимости как примитив и получать верные результаты. 

```javascript
const a = new Int(1) + new Int(2);
console.log(a); // 3
```

## Описание методов

### Математические методы:

* `add(term: INumberType | number)` - прибавляет к числу число из аргумента, аналог оператора `+`.
* `subtract(subtrahend: INumberType | number)` - отнимает от числа число из аргумента, аналог оператора `-`.
* `multiply(multiplier: INumberType | number)` - умножает число на число из аргумента, аналог оператора `*`.
* `devide(devider: INumberType | number)` - делит число на число из аргумента, аналог оператора `/`.
* `mod(devider: INumberType | number)` - остаток от деления на число из аргумента, аналог оператора `%`.
* `pow(exponent: INumberType | number)` - возводит число в степень числа из аргумента, аналог оператора `**`.

Для других операций предусмотрен статический объект TypeMath, аналогичный [Math](https://developer.mozilla.org/ru/docs/Web/JavaScript/Reference/Global_Objects/Math) для работы с типизироваными числовыми типами данных.

### Методы инкрементирования/декрементирования:

* `inc()` - добавляет еденицу к числу, аналог оператора `++`.
* `dec()` - отнимает еденицу от числа,  аналог оператора `--`.

### Методы бинарного сдвига:

* `shiftLeft(posCount: number)` - побитовый сдвиг влево на колличество бит из аргумента с учетом переполнения, аналог опертора `<<`.
* `shiftRight(posCount: number)` - побитовый сдвиг вправо на коллисчество бит из аргумента, аналог оператора `>>`.

### Бинарные методы:

* `binOr(arg: INumberType | number)` - возвращает результат бинарного _ИЛИ_ числа и аргумента, анлог оператора `|`.
* `binAnd(arg: INumberType | number)` - возвращает результат бинарного _И_ числа и аргумента, анлог оператора `&`.
* `binNot()` - инвертирует биты числа, аналог оператора `~`.
* `xor(arg: INumberType | number)` - возвращает результат исключающего _ИЛИ_ числа и аргумента, анлог оператора `^`.

### Логические методы:

* `or(arg: INumberType | number)` - аналог оператора `||`.
* `and(arg: INumberType | number)` - аналог оператора `&&`.
* `not()` - возвращает результат отрицания значения числа, аналог оператора `!`.

### Методы равенства:

* `equal(exponent: INumberType | number)` - сравнивает значения чисел и возвращает `true` если они равны, аналог оператора `==`
* `tEqual(exponent: INumberType | number)` - сравнивает значения чисел и их тип и возвращает `true` если они равны, аналог оператора `===`.
* `notEqual(exponent: INumberType | number)` - сравнивает значения чисел и возвращает `true` если они равны, аналог оператора `!=`
* `tNotEqual(exponent: INumberType | number)` - - сравнивает значения чисел и их тип и возвращает `true` если тип или значения не равны, аналог оператора `!==`.
* `more(arg: INumberType | number)` - сравнивает значение числа и часла из аргумента, возвращет `true` если чсило из аргумента больше, аналог оператора `<`.
* `moreOrEqual(arg: INumberType | number)` - сравнивает значение числа и чаисла из аргумента, возвращет `true` если чсило из аргумента больше или равно, аналог оператора `<=`.
* `less(arg: INumberType | number)` - сравнивает значение числа и часла из аргумента, возвращет `true` если чсило из аргумента меньше, аналог оператора `>`.
* `lessOrEqual(arg: INumberType | number)` - сравнивает значение числа и чаисла из аргумента, возвращет `true` если чсило из аргумента меньше или равно, аналог оператора `>=`.

_Примечание:_ все методы равенства возвращают значения тип boolean.

## TypeMatch

## Примеры

