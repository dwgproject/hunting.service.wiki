IModuleRepository<TResult, TParam> - reprezentuje bazowy (ogólny) kontrakt dla tabel
IUserRepository - konktrakt dla konkretnej tabeli, może być rozszerzany poprzez metody rozszerzeń 
Przykład dla userów. Mam ogólny kontrakt dodający pozycję, aktualizujący, usuwający i pobierający. W przyszłości 
będę potrzebował bardziej wyspecjalizowanych danych (np pobieranie po dacie) - dodaję metodę rozszerzeń gdzie implementuję 
pobieranie po dacie.

