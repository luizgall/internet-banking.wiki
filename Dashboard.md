## DashboardComponent
**selector:** `app-dashboard`

```
constructor(
	private http: HttpClient, 
	private router: Router,
	private extratoService: ExtratoService,
	private toasterService: ToasterService,
	public token:TokenService,
	public userData: UserDataService
)
```

* **Descrição:** Componente responsável pela tela principal, após o login do usuário. Nela são mostrados os dados como nome, conta, saldo e extrato.