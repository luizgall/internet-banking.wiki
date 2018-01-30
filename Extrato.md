## ExtratoComponent
**selector:** `app-extrato`

```
constructor(
	private extratoService: ExtratoService, 
	private http: HttpClient, 
	private toaster: ToasterService,
	public token: TokenService,
	public userData: UserDataService,	
) {
}
```

* **Descrição:** Componente responsável pelo extrato da conta.

### _applyFilter()_

* **Descrição:** Função utilizada para filtrar os extratos do cliente. É exigido que se passe uma `string` como parâmetro.

## ExtratoService

```
constructor(
	private http: HttpClient,
	public token: TokenService
) {}
```

### _public getExtract()_

* **Descrição:** A função getExtract() recebe três parâmetros e faz a autenticação na [API de extrato](https://ng-bankline.herokuapp.com/api/extrato);

* **Parâmetros:** `apiKey:any, account:any, cb:any`