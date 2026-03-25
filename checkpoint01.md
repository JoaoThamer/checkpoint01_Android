# Projeto de navegação entre telas

## Descrição
Este projeto tem como objetivo treinar a navegação entre diferentes telas de um APP android, utilizando o Navigation Compose, possuindo passagens de parâmetros obrigatóris, opcionais e multiplos parâmetros.

# Primeira alteração

### MainActivity:
No parâmetro do composable perfil, foi adicionado um **/{nome}** que contem o nome do usuário.
Criamos uma variável para recuperar o nome recebido, indicando-a com "?" para indicar a possibilidade do valor recebido ser nulo. 
Passamos a variável **nome** para o **PerfilScreen** como argumento, por ter apossibilidade de ser um valor **null**, colocamos "!!" após o **nome** para que o programa não dê erro caso o nome seja nulo.

### MenuScreen:
Button(
onClick = { navController.navigate("perfil/Nome do usuário aqui") 

No botão, adicionamos "/Nome do usuário aqui", que é onde o valor **nome** será passado manualmente.

### PerfilScreen:
 Na função **PerfilScreen** adicionamso o parâmetro **nome: String** e passamos seu valor no text com **text = "PERFIL - $nome"**, assim mostrando o nome junto com o perfil. (Neste caso seráexibido "PERFIL - Nome do usuário aqui")

---

# Segunda alteração

### MainActivity:
No parâmetro do composable pedidos, foi adicionado um **pedidos?cliente={cliente}**, utilizando o "?" para indicar a nulabilidade do parâmetro, tornando-o opcional. No arguments colocamos um valor padrão para caso não seja atribuído nenhum valor a ele, o valor padrão será mostrado no lugar.

### PedidosScreen:
Na função **PedidosScreen** adicionamso o parâmetro **cliente: String?**, com um "?" para indicar que valor nenhum pode ter sido atribuído, assim usando o valor default. Passamos seu valor no text com **text = "PEDIDOS - $cliente"**, mostrando a valor default por nenhum valor ter sido atribuído. 

---

# Terceira alteração

### MenuScreen:

onClick = { navController.navigate("pedidos?cliente=Cliente XPTO")

No botão, adicionamos "pedidos?cliente=Cliente XPTO", que irá passar "cliente", como parâmetro opcional, tendos seu valor atribuído na chamada "XPTO".

---

# Quarta alteração 

### MainActivity:

Agora no composable do perfil adicionamos também um "/{idade}". Criamos uma arguments para armazenar a lista de dos argumentos, agora que temos nome e idade sendo passados, além de identificar seus respectivos tipos para a lista, já que são detipos diferentes.
Criamos uma variável para recuperar a idade recebida da mesma forma que o nome. Adicionamos ela como argumento no PerfilScreen com os "!!" para não dar problema em caso de ser nulo. 

### MenuScreen:

Button(
onClick = { navController.navigate("perfil/Nome do usuário aqui/27")

Adicionamso uma idade "/27" aos argumentos passados.

### PerfilScreen: 

Na função **PerfilScreen** adicionamso o parâmetro **idade: Int** e passamos seu valor no text com **text = "PERFIL - $nome tem $idade anos"** , assim mostrando o nome e a idade junto com o perfil. (Neste caso seráexibido "PERFIL - Nome do usuário aqui tem 27 anos")

