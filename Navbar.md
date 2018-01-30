## NavbarComponent
**selector:** `app-extrato`

```
constructor(
	private router: Router,
	private http: HttpClient,
	private route: ActivatedRoute,
	public token: TokenService,
	public userData: UserDataService
) {}
```

* **Descrição:** Componente responsável pela barra de navegação.

### _desconectar()_

* **Sintaxe**
```
desconectar(){
	this.token.token.value = ""
	this.token.token.status = false
	this.router.navigate(['/login'])
}
```

* **Descrição:** Função utilizada para encerrar a sessão (logout) do usuário, direcionando-o novamente para tela de login.