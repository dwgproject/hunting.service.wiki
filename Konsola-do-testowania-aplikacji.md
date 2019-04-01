**Infrastruktura:**
* ICommand - reprezentuje pojedynczą komendę w konsoli np. exit, add, login. Niektóre komendy dostępne są ogólnie np exit, help, ale większość znajduje się w poszczególnych katalogach/modułach. Przykład: moduł user ma swoją metodę add i moduł role może mieć swoją metodę add.
* IDictionary - reprezentuje moduł (katalog) grupujący inne moduły bądź komendy

Użyte biblioteki:
* https://github.com/tonerdo/readline
* https://github.com/commandlineparser/commandline