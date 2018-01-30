## TransferenciaComponent
**selector:** `app-transferencia`

```
constructor(
	private http: HttpClient,
	private transferenciaService: TransferenciaService,
	private router: Router,
	private userData: UserDataService,
	private toasterService: ToasterService,
	public token: TokenService
) {}
```

* **Descrição:** Componente utilizado pela tela de transferências.

## TransferenciaService
```
constructor(
	private http: HttpClient, 
	public token: TokenService
) { }
```

### _public transfer()_

* **Descrição:** A função transfer() recebe seis parâmetros e faz a autenticação na [API de transferência](https://ng-bankline.herokuapp.com/api/transferencia).

* **Parâmetros:** (`email, apiKey, token, value, dest, cb`)