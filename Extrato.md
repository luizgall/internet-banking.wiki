## ExtratoComponent
**selector:** `app-extrato`

**constructor** `(extratoService: ExtratoService, http: HttpClient, global: Globals, token:TokenService)`

## ExtratoService

**constructor** (`http: HttpClient, token: TokenService`)

### _public getExtract()_

* **Descrição:** A função getExtract() recebe três parâmetros e faz a autenticação na [API de extrato](https://ng-bankline.herokuapp.com/api/extrato);

* **Parâmetros:** `apiKey:any, account:any, cb:any`