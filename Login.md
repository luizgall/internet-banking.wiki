## LoginComponent

* **selector:** `app-login`

* **constructor** (`loginService:LoginService, global:Globals`)


## LoginService
* **constructor** (`http:HttpClient, router:Router, toasterService:ToasterService, token:TokenService`)

### _public tryLogin()_

* **Descrição:** A função tryLogin() recebe quatro parâmetros e faz a autenticação na [API de login](https://ng-bankline.herokuapp.com/api/login). Caso retorne `true`, o status de seu token é validado e o usuário tem acesso á sua conta. Se `false`, seu Toaster é acionado com uma mensagem de erro para o usuário solicitando que o mesmo verifique os dados inseridos;

* **Parâmetros:** `account:any, password:any, apiKey:any, logado:any`