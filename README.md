# Iheritance
Inheritance asosiy qoidalari (Java)
 extends orqali amalga oshiriladi

Bola klass ota klassdan meros oladi:

class B extends A { }
 Java’da class → class faqat bitta bo‘ladi

❌ Multiple inheritance yo‘q (klasslar orasida)

class C extends A, B // ❌ xato

✅ Lekin interface orqali bo‘ladi:

class C implements A, B // ✅
\\ private a’zolar meros olinmaydi
class A {
    private int x;
}

x bola klassda to‘g‘ridan-to‘g‘ri mavjud emas.

Lekin:

public

protected

default

meros olinadi (package’ga bog‘liq).

 Konstruktorlar meros olinmaydi

❌ Konstruktorlar inherit qilinmaydi
✅ Lekin super() orqali chaqiriladi

class B extends A {
    B() {
        super(); // ota klass konstruktori
    }
}
 final klass meros olinmaydi
final class A { }
class B extends A { } // ❌ xato
 final metod override qilinmaydi
class A {
    final void test() {}
}
class B extends A {
    void test() {} // ❌ xato
}
static metod override qilinmaydi

Ular hide qilinadi:

class A {
    static void show() {}
}
class B extends A {
    static void show() {}
}
 Override qoidalari

Metod nomi bir xil bo‘lishi kerak

Parametrlar bir xil

Return type mos (covariant bo‘lishi mumkin)

Access modifier kengroq bo‘lishi mumkin, torroq emas

protected → public // ✅
public → protected // ❌
 super kalit so‘zi

super.method() → ota metod

super.variable → ota field

super() → ota konstruktor

 “is-a” munosabati bo‘lishi shart

Inheritance faqat shunda ishlatiladi:

Dog is an Animal  ✅
Car is an Engine  ❌
Access modifier bo‘yicha meros olish
Modifier	Bola klass
public	✅
protected	✅
default	✅ (bir package’da)
private	❌
Eng muhim eslab qolishlar (interview uchun)

Java’da class multiple inheritance yo‘q

private va constructor meros olinmaydi

final class → extend qilinmaydi

Override’da access toraymaydi

static metod override qilinmaydi

Agar xohlasang:

