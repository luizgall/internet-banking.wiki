## TransferenciaComponent
**selector:** `app-transferencia`

**constructor** (`http: HttpClient, transferenciaService: TransferenciaService, router: Router, global: Globals, toasterService: ToasterService, token: TokenService`)

## TransferenciaService
**constructor** (`http: HttpClient, token:TokenService`)

### _public transfer()_

* **Descrição:** A função transfer() recebe seis parâmetros e faz a autenticação na [API de transferência](https://ng-bankline.herokuapp.com/api/transferencia);

* **Parâmetros:** (`email, apiKey, token, value, dest, cb`)