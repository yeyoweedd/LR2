# Лабораторная работа 2

### Задача 1
Ввел три переменные, обозначающие стороны треугольника. Далее, пользуясь тем, что каждая сторона треугольника должна быть меньше суммы двух других, ввожу условие.
```c++
#include <iostream>
using namespace std;
int main()
{
    int a, b, c;
    cin >> a >> b >> c;
    if ((b + c > a) && (a + c > b) && (a + b > c))
    cout << "YES";
    else
    cout << "NO";
    return 0;
}
```

### Задача 2
Ввел три переменные и с помощью неравенств рассмотрел все возможные варианты расстановки этих переменных в ряду.
```c++
#include <iostream>
using namespace std;
int main()
{
    int a, b, c;
    cin >> a >> b >> c;
    if ((a >= b && a <= c) || (a >= c && a <= b))
    cout << a;
    if ((b >= a && b <= c) || (b >= c && b <= a))
    cout << b;
    if ((c >= a && c <= b) || (c >= b && c <= a))
    cout << c;
    return 0;
}
```

### Задача 3.1
Ввел три переменные, неравенствами проверил, составляют ли они возрастающий список.
```c++
#include <iostream>
using namespace std;
int main()
{
    int a, b, c;
    cin >> a >> b >> c;
    if (a < b && b < c)
    cout << "YES";
    else
    cout << "NO";
    return 0;
}
```

### Задача 3.2
То же самое, что и в предыдущем задании, только теперь числа в ряду могут быть равны друг другу.
```c++
#include <iostream>
using namespace std;
int main()
{
    int a, b, c;
    cin >> a >> b >> c;
    if (a <= b && b <= c)
    cout << "YES";
    else
    cout << "NO";
    return 0;
}
```
