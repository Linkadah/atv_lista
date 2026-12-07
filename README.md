# atv_lista
# 1. "Qual é a diferença entre autenticação e autorização? Exemplifique com o projeto.
R: Autenticação é o processo de confirmar a identidade de quem está fazendo a requisição, validando suas credenciais. E autorização é o processo de verificar se o usuário já autenticado tem permissão para executar uma determinada operação.

# 2. Para que servem SecurityFilterChain, UserDetailsService e PasswordEncoder?
R: SecurityFilterChain define a corrente de filtros de segurança que intercepta todas as requisições HTTP antes de chegarem aos Controllers. UserDetailsService, é a interface encarregada de buscar e carregar os dados do usuário (login, senha  codificada e perfis/papéis) para o processo de autenticação. PasswordEncoder, componente responsável por aplicar algoritmos de hash criptográfico nas senhas e compará-las com segurança durante o login.

# 3. Qual é a diferença entre os códigos HTTP 401 e 403?
R: 401 Unauthorized não autenticado: Indica falha na autenticação. 403 Forbidden proibido: Indica falha na autorização.

# 4. Como as regras de acesso foram configuradas?
R: As regras foram configuradas na classe SecurityConfig dentro do método securityFilterChain(HttpSecurity http) por meio de authorizeHttpRequests e requestMatchers

# 5. O que é CSRF e como foi tratado no projeto?"
R: Cross-Site Request Forgery é um tipo de ataque em que um site malicioso explora a sessão ativa do navegador de um usuário autenticado para disparar ações indesejadas em outra aplicação sem o consentimento dele.
