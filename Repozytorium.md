IModuleRepository<TResult, TParam> - reprezentuje bazowy (ogólny) kontrakt dla tabel
IUserRepository - konktrakt dla konkretnej tabeli, może być rozszerzany poprzez metody rozszerzeń 
Przykład dla userów. Mam ogólny kontrakt dodający pozycję, aktualizujący, usuwający i pobierający. W przyszłości 
będę potrzebował bardziej wyspecjalizowanych danych (np pobieranie po dacie) - dodaję metodę rozszerzeń gdzie implementuję 
pobieranie po dacie.

Utworzenie bazy danych:
Z poziomu HuntRepository najpierw trzeba zrobić migrację: add-migration <nazwa własna migracji>. Jak zakończy się powodzeniem to polecenie update-database (polecenia w PowerShell).

Startup.cs

        public void ConfigureServices(IServiceCollection services)
        {
            services.Configure<CookiePolicyOptions>(options =>
            {
                // This lambda determines whether user consent for non-essential cookies is needed for a given request.
                options.CheckConsentNeeded = context => true;
                options.MinimumSameSitePolicy = SameSiteMode.None;
            });

            var connectionString = @"Data Source=PATRYK\SQLEXPRESS;Initial Catalog=TestPrime;Integrated Security=True";
            services.AddDbContext<HuntContext>(options => options.UseSqlServer(connectionString));
            services.AddScoped<IUserRepository, UserRepository>();
            services.AddScoped<IRoleRepository, RoleRepository>();

            services.AddMvc().SetCompatibilityVersion(CompatibilityVersion.Version_2_2);
        }


