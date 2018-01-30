## LoginComponent

* **selector:** `app-login`

```
constructor(
	private loginService: LoginService, 
	public userData: UserDataService
){}
```

* **Descrição:** Componente responsável pelo formulário de login


## LoginService
```
constructor(
	private http: HttpClient, 
	private router: Router,
	private toasterService: ToasterService,
	public token:TokenService, 
	public userData: UserDataService
) {}
```

### _public tryLogin()_

* **Descrição:** A função tryLogin() recebe quatro parâmetros e faz a autenticação na [API de login](https://ng-bankline.herokuapp.com/api/login). Caso retorne `true`, o status de seu token é validado e o usuário tem acesso á sua conta. Se `false`, seu Toaster é acionado com uma mensagem de erro para o usuário solicitando que o mesmo verifique os dados inseridos;

* **Parâmetros:** `account:any, password:any, apiKey:any, logado:any`


## ChecarloginService
```
constructor(
	public token:TokenService
) { }
```

### _public isLogin()_
* **Sintaxe**
```
public isLogin(){
	if(this.token.token.status){	
		return true
	} else{
		return false
	}
}
```

* **Descrição:** Função que valida se o usuário está logado no sistema

## LoginGuard
```
constructor(
	private router: Router,
	private loginService: LoginService,
	public token:TokenService
) { }
```

### _canActivate()_
* **Sintaxe**

```
	canActivate( ){
		if (!this.token.token.status) {
			this.router.navigate(['/login']);				
			return false;
		} else {
			return true;
		}
	}
```

* **Descrição:** Função que verifica se o usuário está ativo no sistema. Caso esteja expirado, ou o usuário não possua token, o mesmo é direcionado para tela de login.