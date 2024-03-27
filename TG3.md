**Integrantes do Grupo:**

Carlos Gabriel - TIA: 42271738

Lucca Pivoto - TIA: 32314639

# Especificação Suplementar

### Introdução
Este documento é o repositório de todos os requisitos do Projeto referente ao nosso aplicativo.

### Requisitos Iniciais:
O usuário pode visualizar dicas para priorizar e cuidar da saúde mental;
O usuário pode acessar a área para realizar diariamente o feedback de como foi o seu dia
O usuário pode visualizar o relatório geral criado com base nos seus feedbacks diários de como foi o seu dia;
O usuário pode marcar a sua consulta com o psicólogo.

### Requisitos Funcionais:
O usuário pode visualizar dicas para priorizar e cuidar da saúde mental;
Na base de dicas sobre saúde mental ele pode filtrar temas que sejam de maior interesse;
O usuário pode acessar a área para realizar diariamente o feedback de como foi o seu dia;
O usuário pode visualizar o relatório geral criado com base nos seus feedbacks diários de como foi o seu dia;
Usuário não tem acesso às informações de outros usuários do app;
O usuário pode marcar a sua consulta com o psicólogo.

### Requisitos Não Funcionais:
O usuário só pode escrever um relato por dia, com no máximo 200 caracteres;
Uma ferramenta irá buscar palavras chaves no seu relato para tentar entender o motivo dele ter avaliado o seu dia como (ruim, regular, bom, ótimo);
Por questões de segurança o usuário deve realizar um reconhecimento facial antes de entrar na consulta com o psicólogo
### Segurança
Toda utilização requer autenticação do usuário.
Todos os Profissionais cadastrados devem enviar um diploma ou certificado para atuar no aplicativo, que a veracidade será checada pela nossa equipe.
Todos os usuários cadastrados concordam com os termos de uso do aplicativo.
### Usabilidade
O cliente poderá acessar seu relatório dos dias feitos em uma aba do aplicativo, dessa forma:
O cliente pode verificar seus antigos relatos escritos
O cliente poderia marcar uma consulta baseado em algum dia que ele queira discutir com um profissional.

O cliente poderá trocar suas informações pessoais do seu perfil, caso deseje, dessa forma:
Caso o cliente tenha trocado alguma de suas informações como: e-mail , gênero , numero de telefone  ou nome , de maneira mais simples e pratica
O cliente fica impossibilitado de criar outras contas, pois não é possível alterar o cpf da conta.

Uma interface amigável é importante para que o cliente se sinta acolhido e se sinta confortável em compartilhar suas experiencias e relatos com o aplicativo, e que qualquer um sinta que consegue utilizar todas as funções do aplicativo sem problemas.
Para que o cliente se sinta mais acolhido, criaremos uma pagina contendo dicas sobre saúde mental que poderiam ser filtradas pelo cliente para um maior interesse em certos assuntos, assim podendo procurar ajuda mesmo sem divulgar seus relatos, caso seja um assunto mais amplo.



## Confiabilidade
### Confiabilidade dos dados:
Os dados dos usuários estariam protegidos pelos termos de uso do aplicativo, e qualquer violação dos termos apresentados, resultaria no banimento da conta.
### Dificuldade na perda de dados:
Os dados dos usuários (tanto relatos quanto informações pessoais) seriam salvos imediatamente na nuvem e de mês em mês o aplicativo criaria um backup dos dados armazenados em um banco de dados em outro servidor, assim caso o aplicativo falhe por alguma razão, todos os dados estariam salvos em 2 lugares diferentes.

## Desempenho
O processo de relatar como foi seu dia, pode ser uma tarefa difícil e chata, portanto nosso aplicativo deixaria o cliente relatar como foi seu dia mesmo offline, e os dados do relato seriam enviados para o servidor assim que o usuário se conectasse na internet novamente, o avisando através de uma notificação, assim o cliente não teria que ficar esperando nenhuma tela carregar e poderia escrever os relatos mesmo estando sem rede.

## Nível de Importância dos Requisitos:
### Requisitos funcionais:
RF        O usuário pode acessar a área para realizar diariamente o feedback de como foi o seu dia;---ALTA <br>
RF   O usuário pode visualizar o relatório geral criado com base nos seus feedbacks diários de como foi o seu dia;---ALTA<br>
RF        O usuário pode marcar a sua consulta com o psicólogo;---ALTA<br>
RF         O usuário pode visualizar dicas para priorizar e cuidar da saúde mental;---Média<br>
RF        Na base de dicas sobre saúde mental ele pode filtrar temas que sejam de maior interesse; ---Media<br>
### Requisitos não funcionais:
RNF      Uma ferramenta irá buscar palavras chaves no seu relato para tentar entender o motivo dele ter avaliado o seu dia como (ruim, regular, bom, ótimo);---ALTA<br>	
RNF      Usuário não tem acesso às informações de outros usuários do app;--- Alta<br>
RNF     Por questões de segurança o usuário deve realizar um reconhecimento facial antes de entrar na consulta com o psicólogo;---Baixa<br>
RNF      O usuário só pode escrever um relato por dia, com no máximo 200 caracteres;---Baixa<br>
