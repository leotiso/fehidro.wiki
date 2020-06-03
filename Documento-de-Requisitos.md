# **Requisitos Funcionais**
RF1 – Cadastrar perfil de Administrador Secretaria Executiva

RF1.1 Os desenvolvedores do sistema devem cadastrar diretamente no Banco de Dados o seguinte usuário no sistema:
* Nome:
* Sobrenome:
* CPF:
* Data de nascimento:
* Perfil de acesso: Administrador Secretaria Executiva
* Telefone Celular
* E-mail
* Login
* Senha

**RF2 – Perfil de acesso Administrador Secretaria Executiva**

RF2.1 Exibir os módulos do sistema de acordo com as permissões atreladas ao perfil de acesso do usuário autenticado.

RF2.2 O sistema deve permitir as seguintes funções:

* Cadastrar funcionário da secretaria executiva
* Pesquisar funcionário da secretaria executiva
* Alterar permissão do funcionário da secretaria executiva
* Exibir funcionário da secretaria executiva
* Inativar funcionário da secretaria executiva
* Reativar funcionário da secretaria executiva
* Cadastrar deliberação
* Pesquisar deliberação
* Alterar deliberação
* Exibir deliberação
* Cadastrar avaliador CT-PG
* Pesquisar avaliador CT-PG
* Exibir avaliador
* Alterar permissão do avaliador CT-PG
* Inativar avaliador CT-PG
* Reativar avaliador CT-PG
* Cadastrar critério de avaliação por nível
* Consultar critério de avaliação por nível
* Alterar critério de avaliação por nível
* Cadastrar PDC
* Pesquisar PDC
* Alterar PDC
* Cadastrar proposta 
* Pesquisar proposta 
* Alterar proposta
* Cadastrar instituição
* Alterar instituição
* Consultar instituição
 
**RF3 – Perfil de acesso Secretaria(o) Executiva(o)**

RF3.1 Exibir os módulos do sistema de acordo com as permissões atreladas ao perfil de acesso do usuário autenticado.

RF3.2 O sistema deve permitir as seguintes funções:

* Cadastrar deliberação
* Pesquisar deliberação
* Alterar deliberação
* Exibir deliberação
* Cadastrar avaliador CT-PG
* Pesquisar avaliador CT-PG
* Exibir avaliador
* Alterar permissão do avaliador CT-PG
* Inativar avaliador CT-PG
* Reativar avaliador CT-PG
* Cadastrar critério de avaliação por nível
* Consultar critério de avaliação por nível
* Alterar critério de avaliação por nível
* Cadastrar PDC
* Pesquisar PDC
* Alterar PDC
* Cadastrar proposta 
* Pesquisar proposta 
* Alterar proposta 
* Cadastrar instituição
* Alterar instituição
* Consultar instituição

**RF4 – Perfil de acesso Avaliador CT-PG**

RF4.1 Exibir os módulos do sistema de acordo com as permissões atreladas ao perfil de acesso do usuário autenticado.

RF4.2 O sistema deve permitir as seguintes funções:

* Alterar dados cadastrais 


**RF5 – Cadastrar funcionário da Secretaria Executiva**

RF5.1 Eu como Administrador Secretaria Executiva desejo cadastrar um funcionário no sistema com os seguintes dados:

* Nome 
* Sobrenome
* CPF
* Perfil de acesso
* E-mail
* Telefone Celular


RF5.2 Após logar no sistema, o usuário deve ser redirecionado para a página inicial do Sistema e ao clicar em Secretaria Executiva o sistema deve exibir no menu o botão “Cadastrar secretário(a) executivo(a)”.

RF5.3 Ao clicar em “Cadastrar secretário(a) executivo(a)”, o usuário será redirecionado para a tela de preenchimento de informações.

RF5.4 O sistema deve validar os campos da seguinte forma:

RF5.4.1. Nome: Campo somente letras com limite máximo de 30 caracteres, preenchimento obrigatório.

RF5.4.2 Sobrenome: Campo somente letras com limite máximo de 255 caracteres, preenchimento obrigatório.

RF5.4.3 CPF: Campo com somente números e validação de 11 dígitos e verificar se o CPF digitado é valido, e exibir a máscara para CPF, preenchimento obrigatório.

RF5.4.4 Data de nascimento: Campo no formato dd/mm/yyyy com exibição de máscara e validar para ser aceito somente números, preenchimento obrigatório.

RF5.4.5 Perfil de acesso: Exibir para o usuário em forma de lista as duas opções: Secretária(o) Executiva(o) ou Administrador Secretaria Executiva, exigir preenchimento obrigatório de no mínimo um e no máximo um perfil.

RF5.4.6 E-mail: Campo com letras e números, verificação para saber se o e-mail digitado está  no padrão correto, exigir preenchimento obrigatório.

RF5.4.7 Telefone Celular: Campo somente números com tamanho de 11 caracteres, com formatação de máscara (XX) XXXXX-XXXX, exigir preenchimento obrigatório.

RF5.5 Quando o usuário clicar em Cadastrar após inserir todas as informações obrigatórias, o sistema deve exibir a mensagem “Cadastro efetuado com sucesso, as informações de login e senha serão enviadas para o e-mail informado”.

RF5.6 Após o usuário se cadastrar o sistema deve enviar o login e senha pelo e-mail informado, seguindo os padrões:

RF5.6.1 Login: utilizar o nome, o ponto e o último sobrenome. Exemplo: usuário.teste

RF5.6.2 – Senha: No mínimo e no máximo de 10 caracteres. Contendo: Dígitos, letras maiúsculas, letras minúsculas e caracteres especiais.

**RF6 – Pesquisar funcionário da Secretaria Executiva**

RF6.1 Eu como Administrador Secretaria Executiva desejo pesquisar um funcionário utilizando uma das seguintes informações:

* Nome
* Sobrenome
* CPF
* Perfil de acesso

RF6.2 Após o usuário estar logado, o sistema deve exibir o botão “Secretaria Executiva”.

RF6.3 Após o usuário clicar em “Secretaria Executiva” deve exibir no menu o botão “Pesquisar funcionário”.

RF6.4 O sistema deve validar os seguintes campos:

RF6.4.1 Nome -  O usuário deve digitar no máximo 30 caracteres e somente letras.

RF6.4.2 Sobrenome - O usuário deve digitar no máximo 255 caracteres e somente letras.

RF6.4.3 CPF – O usuário deve digitar apenas números e o sistema deve exibir a máscara para CPF.

RF6.4.4 O Perfil de Acesso deve listar os perfis Administrador Secretaria Executiva ou Secretária(o) Executiva(o) e carregá-los em uma lista, o usuário deve selecionar no mínimo um e no máximo um. 

RF6.5 Nenhum dos campos de filtro deve aceitar valores em branco.

RF6.6 O sistema deve retornar as informações Nome Completo, CPF, E-mail, Perfil de Acesso de acordo com o filtro selecionado e exibi-las na tela.

RF6.7 O sistema deve permitir classificar de A-Z por nome.

RF6.8 O sistema deve permitir classificar de Z-A por nome.

**RF7 – Alterar permissão do funcionário da Secretaria Executiva**

RF7.1 Eu como Administrador da Secretaria Executiva desejo alterar o Perfil de um funcionário de acordo com as demandas das funções.

RF7.2 Eu como Administrador Secretaria Executiva desejo pesquisar um funcionário utilizando uma das seguintes informações:

* Nome
* Sobrenome
* CPF
* Perfil de acesso

RF7.3 Após o usuário estar logado, o sistema deve exibir o botão “Secretaria Executiva”.

RF7.4 Após o usuário clicar em “Secretaria Executiva” deve exibir no menu o botão “Pesquisar funcionário”.

RF7.5 Após retornar a informação de acordo com o filtro da pesquisa, o sistema deve habilitar o campo Perfil de Acesso do usuário pesquisado.

RF7.6 O sistema deve exibir os perfis Administrador de Secretaria Executiva e Secretária(o) Executiva(o) e carregá-los em uma lista.

R7.7 O usuário deve escolher um perfil diferente do que o funcionário está atrelado.

R7.8 Após o usuário escolher um perfil ele deve clicar em Salvar para efetivar as alterações.

R7.9 Se o usuário não quiser alterar, deve clicar no botão Cancelar e a alteração não será feita, sendo redirecionado para a página anterior.

**RF8 – Exibir funcionário da Secretaria Executiva**

RF8.1 Eu como Administrador da Secretaria Executiva desejo ver em tela todas os funcionários e administradores da Secretaria Executiva.

RF8.2 Eu como Administrador da Secretaria Executiva desejo ver os seguintes campos:

* Nome Completo
* CPF
* E-mail
* Perfil de Acesso

RF8.3 Após o usuário estar logado, o sistema deve exibir o botão “Secretaria Executiva”.

RF8.4 Após o usuário clicar em “Secretaria Executiva” deve exibir o botão “Listar todos os funcionários e administradores”.

RF8.5 O campo nome completo deve ser exibido mesclando os campos Nome e Sobrenome cadastrados.

RF8.6 O sistema deve permitir classificar de A-Z por nome.

RF8.7 O sistema deve permitir classificar de Z-A por nome.

**RF9 – Inativar funcionário da Secretaria Executiva**

RF9.1 Eu como Administrador Secretaria Executiva desejo inativar um funcionário no sistema quando ele não fizer mais parte do Departamento.

RF9.2 Eu como Administrador Secretaria Executiva desejo pesquisar um funcionário utilizando uma das seguintes informações:

* Nome
* Sobrenome
* CPF
* Perfil de acesso

RF9.3 Após o usuário estar logado, o sistema deve exibir o botão “Secretaria Executiva”.

RF9.4 Após o usuário clicar em “Secretaria Executiva” deve exibir no menu o botão “Inativar funcionário”.

RF9.5 Após o usuário ser redirecionado para a página “Inativar funcionário”,  deverá aparecer em tela o campo “Pesquisar funcionário”.

RF9.6 Após retornar a informação de acordo com o filtro da pesquisa, o sistema deve habilitar o campo de Inativar do usuário pesquisado e também o campo Motivo.

RF9.7 O usuário deve digitar no Campo “Motivo” o motivo da inativação no campo.

RF9.8 O campo motivo deve ser validado para que seja digitado no mínimo 20 caracteres e no máximo 1.000 caracteres.

RF9.9 Após o usuário digitar o motivo ele deve clicar em Inativar para efetivar as alterações.

RF9.10 Se o usuário pesquisado já estiver inativado, deve aparecer a mensagem para o usuário “Usuário já se encontra inativo”.

**RF10 – Reativar funcionário da Secretaria Executiva**

RF10.1 Eu como Administrador Secretaria Executiva desejo reativar um funcionário no sistema no caso dele retornar para o Departamento.

RF10.2 Eu como Administrador Secretaria Executiva desejo pesquisar um funcionário utilizando uma das seguintes informações:

* Nome
* Sobrenome
* CPF
* Perfil de acesso

RF10.3 Após o usuário estar logado, o sistema deve exibir o botão “Secretaria Executiva”.

RF10.4 Após o usuário clicar em “Secretaria Executiva” deve exibir no menu o botão “Reativar funcionário”.

RF10.5 Após o usuário ser redirecionado para a página “Reativar funcionário”,  deverá aparecer em tela o campo “Pesquisar funcionário”.

RF10.6 Após retornar a informação de acordo com o filtro da pesquisa, o sistema deve habilitar o campo de Reativar do usuário pesquisado e também o campo Motivo.

RF10.7 O usuário deve digitar no Campo “Motivo” o motivo da reativação no campo.

RF10.8 O campo motivo deve ser validado para que seja digitado no mínimo 20 caracteres e no máximo 1.000 caracteres.

RF10.9 Após o usuário digitar o motivo ele deve clicar em Reativar para efetivar as alterações.

RF10.10 Se o usuário pesquisado já estiver ativado, deve aparecer a mensagem para o usuário “Usuário já se encontra ativo”.

**RF11 – Cadastrar deliberação**

RF11.1 Eu como Secretaria Executiva desejo cadastrar uma deliberação CBH-BS no sistema com os seguintes dados:

* Número da deliberação
* Ano da deliberação
* Descrição
* Cronograma
* Responsável

RF11.2 Após logar no sistema, o usuário deve ser redirecionado para a página inicial do Sistema e ao clicar em Secretaria Executiva o sistema deve exibir no menu o botão “Cadastrar deliberação”.

RF11.3 Ao clicar em “Cadastrar deliberação”, o usuário será redirecionado para a tela de preenchimento de informações.

RF11.4 O sistema deve validar os campos da seguinte forma:

RF11.4.1 Número da liberação: O sistema deve permitir a inserção somente de números inteiros, com até 6 caracteres, preenchimento obrigatório. 

RF11.4.2 Ano da liberação: O sistema deve permitir inserção no formato ano (yyyy), com no mínimo e máximo 4 caracteres, preenchimento obrigatório. 

RF11.4.3 O sistema deve gerar uma numeração automática conforme a inserção de uma Descrição, vinculado a uma Etapa, sendo a primeira Descrição a Etapa número 1 (um) e crescer em ordem crescente. 

RF11.4.4 Descrição: O sistema deve permitir a inserção de um campo texto de até no máximo 300 caracteres, preenchimento obrigatório.

RF11.4.5 Cronograma: O sistema deve permitir a inserção do campo  no formato data (dd/mm/yyyy) aceitando somente números nesse campo, permitindo mais de uma data para uma Etapa, preenchimento obrigatório.

RF11.5 O sistema deve carregar uma lista com os seguintes responsáveis:

* Secretaria Executiva
* CT-PG
* CT-PG / Secretaria Executiva

RF11.6 O usuário deve escolher um valor da lista dos responsáveis, sendo no mínimo um e no máximo um por Descrição, preenchimento obrigatório.

RF11.7 Quando o usuário clicar em Cadastrar Deliberação após inserir todas as informações obrigatórias, o sistema deve exibir a mensagem “Deliberação cadastrada com sucesso”.

**RF12 – Pesquisar deliberação**

RF12.1 Eu como Secretaria Executiva desejo pesquisar uma deliberação CBH-BS utilizando uma das seguintes informações:

* Número da deliberação
* Ano da deliberação
* Responsável

RF12.2 Após o usuário estar logado, o sistema deve exibir o botão “Secretaria Executiva”.

RF12.3 Após o usuário clicar em “Secretaria Executiva” deve exibir no menu o botão “Pesquisar deliberação”.

RF12.4 O sistema deve validar os seguintes campos:

RF12.4.1 Número da deliberação – O usuário deve digitar somente números no máximo 6 caracteres.

RF12.4.2 Ano da deliberação – O usuário deve digitar somente números no formato (YYYY) no mínimo e no máximo 4 caracteres.

RF12.4.3 Responsável - O sistema deve exibir os valores Secretaria Executiva; CT-PG; CT-PG / Secretaria Executiva, em uma lista, o usuário deve selecionar no mínimo um e no máximo um valor.

RF12.5 Nenhum dos campos de filtro deve aceitar valores em branco.

RF12.6 O sistema deve retornar as informações Número da deliberação, Ano da deliberação, Etapa, Descrição, Cronograma, Responsável de acordo com o filtro selecionado e exibi-las na tela.

RF12.7 O sistema deve permitir classificar de A-Z por Etapa.

RF12.8 O sistema deve permitir classificar de Z-A por Etapa.

**RF13 – Alterar deliberação**

RF13.1 Eu como Secretaria Executiva desejo alterar uma deliberação CBH-BS de acordo com as novas definições definida em Reunião Plenária ou se por um lapso eu escrever algo em desacordo com a publicação da deliberação.

RF13.2 Eu Secretaria Executiva desejo pesquisar uma deliberação CBH-BS utilizando as seguintes informações:

* Número da deliberação
* Ano da deliberação

RF13.3 Após o usuário estar logado, o sistema deve exibir o botão “Secretaria Executiva”.

RF13.4 Após o usuário clicar em “Secretaria Executiva” deve exibir no menu o botão “Pesquisar deliberação”.

RF13.5 Após retornar a informação de acordo com o filtro da pesquisa, e o usuário clicar em uma deliberação, o sistema deve habilitar para alteração os campos Descrição, Cronograma, Responsável.

R13.6 O usuário deve escolher os campos: Descrição, Cronograma, Responsável, e colocar seu digitar seu novo valor de acordo com as validações do RF11.4.

R13.7 Após o usuário digitar os novos valores para um ou todos os campos habilitados deve clicar em Salvar para efetivar as alterações.

R13.8 Se o usuário não quiser alterar, deve clicar no botão Cancelar e a alteração não será feita, sendo redirecionado para a página anterior.

**RF14 – Exibir deliberação**

RF14.1 Eu como Secretaria Executiva desejo ver em tela todas as deliberações CBH-BS.

RF14.2 Eu como Secretaria Executiva desejo ver os seguintes campos:

* Número da deliberação
* Ano da deliberação
* Descrição
* Cronograma
* Responsável

RF14.3 Após o usuário estar logado, o sistema deve exibir o botão “Secretaria Executiva”.

RF14.4 Após o usuário clicar em “Secretaria Executiva” deve exibir o botão “Listar todas as liberações”.

RF14.5 O sistema deve carregar na tela uma lista separada por Ano da deliberação com os valores: Número da deliberação, Ano da deliberação; Descrição; Cronograma; Responsável.

RF14.6 O sistema deve permitir classificar de A-Z por Ano da Deliberação.

RF14.7 O sistema deve permitir classificar de Z-A por Ano da Deliberação.

**RF15 – Cadastrar avaliador CT-PG**

RF15.1 Eu como Secretaria Executiva desejo cadastrar um avaliador CT-PG no sistema com os seguintes dados:

* Nome 
* Sobrenome
* CPF
* Data de nascimento
* Telefone Celular
* Perfil de acesso
* Nome da Instituição
* E-mail
* Data do início do mandato

RF15.2 Após logar no sistema, o usuário deve ser redirecionado para a página inicial do Sistema e ao clicar em Avaliador CT-PG o sistema deve exibir no menu o botão “Cadastrar avaliador”.

RF15.3 Ao clicar em “Cadastrar avaliador” o usuário será redirecionado para a tela de preenchimento de informações.

RF15.4 O sistema deve validar os campos da seguinte forma:

RF15.4.1. Nome: Campo somente letras com limite máximo de 30 caracteres, preenchimento obrigatório.

RF15.4.2 Sobrenome: Campo somente letras com limite máximo de 255 caracteres, preenchimento obrigatório.

RF15.4.3 CPF: Campo com somente números e validação de 11 dígitos e verificar se o CPF digitado é valido, e exibir a máscara para CPF, preenchimento obrigatório.

RF15.4.4 Data de nascimento: Campo no formato dd/mm/yyyy com exibição de máscara e validar para ser aceito somente números, preenchimento obrigatório.

RF15.4.5 Telefone Celular: Campo somente números com tamanho de 11 caracteres, com formatação de máscara (XX) XXXXX-XXXX, exigir preenchimento obrigatório.

RF15.4.6 Perfil de acesso: Exibir para o usuário em forma de lista as opções: Avaliador Titular; Avaliador Suplente; Avaliador Externo, exigir preenchimento obrigatório de no mínimo e no máximo um perfil.

RF15.4.7 Nome da instituição: Exibir para o usuário em forma de lista todos os nomes de instituições cadastrados no sistema, exigir preenchimento obrigatório de no mínimo e no máximo um nome.

RF15.4.8 E-mail: Campo com letras e números, verificação para saber se o e-mail digitado está  no padrão correto, exigir preenchimento obrigatório.

RF15.4.9 Data do Início do Mandato: Campo no formato dd/mm/yyyy com exibição de máscara e validar para ser aceito somente números, preenchimento obrigatório.

RF15.5 Quando o usuário clicar em Cadastrar após inserir todas as informações obrigatórias, o sistema deve exibir a mensagem “Avaliador efetuado com sucesso, as informações de login e senha serão enviadas para o e-mail informado”.

RF15.6 Após o usuário se cadastrar o sistema deve enviar o login e senha pelo e-mail informado, seguindo os padrões:

RF15.6.1 Login: utilizar o nome, o ponto e o último sobrenome. Exemplo: usuário.teste

RF15.6.2 – Senha: No mínimo e no máximo de 10 caracteres. Contendo: Dígitos, letras maiúsculas, letras minúsculas e caracteres especiais.

**RF16 – Pesquisar avaliador CT-PG**

RF16.1 Eu como Secretaria Executiva desejo pesquisar um avaliador utilizando uma das seguintes informações:

* Nome
* Sobrenome
* CPF
* Perfil de acesso

RF16.2 Após o usuário estar logado, o sistema deve exibir o botão “Avaliador CT-PG”.

RF16.3 Após o usuário clicar em “Avaliador CT-PG” deve exibir no menu o botão “ Pesquisar avaliador”.

RF16.4 O sistema deve validar os seguintes campos:

RF16.4.1 Nome -  O usuário deve digitar no máximo 30 caracteres e somente letras.

RF16.4.2 Sobrenome - O usuário deve digitar no máximo 255 caracteres e somente letras.

RF16.4.3 CPF – O usuário deve digitar apenas números e o sistema deve exibir a máscara para CPF.

RF16.4.4 Perfil de Acesso - O sistema deve exibir os valores Avaliador Titular; Avaliador Suplente; Avaliador Exteno em uma lista, o usuário deve selecionar no mínimo e no máximo um valor. 

RF16.5 Nenhum dos campos de filtro deve aceitar valores em branco.

RF16.6 O sistema deve retornar as informações Nome, Sobrenome, CPF, Data de nascimento, Telefone Celular, Perfil de acesso, Instituição, E-mail, de acordo com o filtro selecionado e exibi-las na tela.

RF16.7 O sistema deve permitir classificar de A-Z por nome.

RF16.8 O sistema deve permitir classificar de Z-A por nome.

**RF17 – Exibir avaliador**

RF17.1 Eu como Secretaria Executiva desejo ver em tela todas os avaliadores da CT-PG.

RF17.2 Após o usuário estar logado, o sistema deve exibir o botão “Avaliador CT-PG”.

RF17.3 Após o usuário clicar em “Avaliador CT-PG” deve exibir o botão “Listar todos os avaliadores”.

RF17.4 O sistema deve permitir classificar de A-Z por nome.

RF17.5 O sistema deve permitir classificar de Z-A por nome.

**RF18 – Alterar permissão do avaliador CT-PG**

RF18.1 Eu como Secretaria Executiva desejo alterar o Perfil de um avaliador caso ocorra algum motivo em que influencie no seu mandato.

RF18.2 Eu como Secretaria Executiva desejo pesquisar um avaliador utilizando uma das seguintes informações:

* Nome
* Sobrenome
* CPF
* Perfil de acesso

RF18.3 Após o usuário estar logado, o sistema deve exibir o botão “Avaliador CT-PG”.

RF18.4 Após o usuário clicar em “Avaliador CT-PG” deve exibir no menu o botão “Pesquisar avaliador”.

RF18.5 Após retornar a informação de acordo com o filtro da pesquisa, o sistema deve habilitar os campos Perfil de Acesso e Instituição do usuário pesquisado.

RF18.6 O sistema deve exibir os perfis Avaliador Titular, Avaliador Suplente e Avaliador Externo e carregá-los em uma lista.

RF18.7 O sistema deve exibir as Instituições Sociedade Civil, Municipal, Estadual e carregá-las em uma lista.

R18.8 O usuário deve escolher um perfil ou uma instituição diferente do que o avaliador está atrelado.

R18.9 Após o usuário escolher um perfil ou uma instituição ele deve clicar em Salvar para efetivar as alterações.

R18.10 Se o usuário não quiser alterar, deve clicar no botão Cancelar e a alteração não será feita, sendo redirecionado para a página anterior.

**RF19 – Inativar avaliador CT-PG**

RF19.1 O sistema deve inativar o avaliador automaticamente após 2 anos contado a partir da data informada no campo Data do Início do Mandato. Exemplo: Data do Início do mandato 02/05/2020, no dia 03/05/2022 o usuário deverá ter seu acesso bloqueado não podendo mais logar no sistema.

RF19.2 Eu como Secretaria Executiva desejo inativar um avaliador no sistema quando ele não puder cumprir o seu mandato.

RF19.3 Eu Secretaria Executiva desejo pesquisar um avaliador utilizando uma das seguintes informações:

* Nome
* Sobrenome
* CPF
* Perfil de acesso

RF19.4 Após o usuário estar logado, o sistema deve exibir o botão “Avaliador CT-PG”.

RF19.5 Após o usuário clicar em “Avaliador CT-PG” deve exibir no menu o botão “Inativar avaliador”.

RF19.6 Após o usuário ser redirecionado para a página “Inativar avaliador”,  deverá aparecer em tela o campo “Pesquisar avaliador”.

RF19.7 Após retornar a informação de acordo com o filtro da pesquisa, o sistema deve habilitar o campo de Inativar do avaliador pesquisado e também o campo Motivo.

RF19.8 O usuário deve digitar no Campo “Motivo” o motivo da inativação no campo.

RF19.9 O campo motivo deve ser validado para que seja digitado no mínimo 20 caracteres e no máximo 1.000 caracteres.

RF19.10 Após o usuário digitar o motivo ele deve clicar em Inativar para efetivar as alterações.

RF19.11 Se o usuário pesquisado já estiver inativado, deve aparecer a mensagem para o usuário “Usuário já se encontra inativo”.

**RF20 – Reativar avaliador CT-PG**

RF20.1 Eu como Secretaria Executiva desejo reativar um avaliador no sistema caso seu mandato seja reeleito ou volte a ser membro da Câmara Técnica de Planejamento.

RF20.2 Eu como Secretaria Executiva desejo pesquisar um avaliador utilizando uma das seguintes informações:

* Nome
* Sobrenome
* CPF
* Perfil de acesso

RF20.3 Após o usuário estar logado, o sistema deve exibir o botão “Avaliador CT-PG”.

RF20.4 Após o usuário clicar em “Avaliador CT-PG” deve exibir no menu o botão “Reativar avaliador”.

RF20.5 Após o usuário ser redirecionado para a página “Reativar avaliador”,  deverá aparecer em tela o campo “Pesquisar avaliador”.

RF20.6 Após retornar a informação de acordo com o filtro da pesquisa, o sistema deve habilitar o campo de Reativar do usuário pesquisado e também o campo Motivo.

RF20.7 O usuário deve digitar no Campo “Motivo” o motivo da reativação no campo.

RF20.8 O campo motivo deve ser validado para que seja digitado no mínimo 20 caracteres e no máximo 1.000 caracteres.

RF20.9 Após o usuário digitar o motivo ele deve clicar em Reativar para efetivar as alterações.

RF20.10 Se o usuário pesquisado já estiver ativado, deve aparecer a mensagem para o usuário “Usuário já se encontra ativo”.

**RF21 – Cadastrar critério de avaliação por nível**

RF21.1 Eu como Secretaria Executiva desejo cadastrar um critério de avaliação no sistema com os seguintes dados:

* Nome do critério
* Nome do subcritério
* Título da pontuação
* Valor da pontuação

RF21.2 Após logar no sistema, o usuário deve ser redirecionado para a página inicial do Sistema e ao clicar em “Secretaria Executiva” o sistema deve exibir no menu o botão “Cadastrar critério de avaliação por nível”.

RF21.3 Ao clicar em “Cadastrar critério de avaliação por nível” o usuário será redirecionado para a tela de Exibição dos critérios de avaliação por nível.

RF21.4 O usuário deve clicar no botão “Cadastrar um nome do critério”.

RF21.4.1 O campo Nome do Critério deve ser habilitado para digitar o texto.

RF21.4.2 O critério deve receber uma identificação única e exclusiva, começando pelo número 1 (um) e crescendo em ordem crescente conforme forem inseridos novos critérios. Exemplo: 1. Estrutura da Proposta.

RF21.4.3 O usuário deve clicar em “Salvar Critério” para guardar as informações.

RF21.4.3.1 Após o usuário clicar em “Salvar Critério” será redirecionado para a tela de listagem de Exibição dos critérios de avaliação por nível.

RF21.4.3.2 O critério cadastrado deve ser inserido em uma lista.

RF21.4.3.3 Se o usuário não quiser Inserir um novo Critério, deve clicar no botão “Cancelar”, sendo redirecionado para a tela de listagem de Exibição dos critérios de avaliação por nível.

RF21.5 Após o usuário cadastrar um critério, ele deve cadastrar um subcritério. 

RF21.6 O usuário deve clicar em um dos Critérios listados.

RF21.7 Após escolher um dos critérios cadastrados, o sistema deve perguntar ao usuário a qual Critério ele pertence, criando uma árvore na estrutura Critério, Subcritério.

RF21.7.1 Após clicar no valor da lista escolhendo o Critério, deve ser habilitado o campo Nome do Subcritério para digitar o texto.

RF21.7.2 Este subcritério deverá receber uma identificação única e exclusiva, começando pela letra A e crescer em ordem crescente alfabética. Exemplo: 1.a Apresentação institucional do proponente.

RF21.7.3 Os subcritérios devem ser sempre inseridos ao final da lista do Critério. Exemplo: 

Estrutura da proposta

1.a Apresentação institucional do proponente

1.b Introdução

RF21.7.4 Após o usuário informar o nome do subcritério, deve selecionar quais os tipos de propostas que serão avaliados para aquele subcritério.

RF21.7.4.1 O sistema deve exibir um campo checkbox com os seguintes valores: Estudos; Projetos; Serviços; Obras.

RF21.8 Após o usuário digitar o subcritério, o sistema deve perguntar ao usuário se o subcritério gera desclassificação automática.

RF21.8.1 O Campo de pergunta “Este subcritério gera desclassificação automática?”  deve ser uma Caixa de Seleção com os valores SIM ou NÃO.

RF218.2 É obrigatório o preenchimento de no mínimo e no máximo um valor.

RF21.8.3 O campo de pergunta do RF21.8.1 será utilizado para filtrar e avaliar os Critérios de pontuação das propostas.

RF21.9 O usuário deve clicar em “Salvar Subcritério” para guardar as informações.

RF21.9.1 Após o usuário clicar em “Salvar Subcritério” será redirecionado para a tela de listagem de Exibição dos critérios de avaliação por nível.

RF21.9.2 O subcritério cadastrado deve ser inserido em uma lista.

RF21.9.3 Se o usuário não quiser Inserir um novo Subcritério, deve clicar no botão “Cancelar”, será redirecionado para a tela de listagem de Exibição dos critérios de avaliação por nível.

RF21.10 Após o usuário cadastrar um subcritério, ele deve cadastrar o Título da Pontuação e o Valor da Pontuação.
 
RF21.11 O sistema deve perguntar ao usuário  se ele deseja cadastrar a pontuação para um Critério ou para um Subcritério.

RF21.12 Caso o usuário escolha um Critério deve clicar em um dos Critérios listados.

RF21.12.1 Após clicar no valor da lista escolhendo o Critério, deve ser habilitado o campo Título da Pontuação para digitar o texto.

RF21.12.2 Após o usuário informar o Título da Pontuação, deve habilitar o campo Valor da Pontuação.

RF21.12.3 Após o usuário digitar o valor da Pontuação, deve clicar em “Salvar pontuação” para guardar as informações.

RF21.12.4 Se o usuário não quiser Inserir o Título da Pontuação e o seu Valor, deve clicar no botão “Cancelar”, sendo redirecionado para a tela de listagem de Exibição dos critérios de avaliação por nível.

RF21.12.5 Após o usuário clicar em “Salvar pontuação” o sistema deve perguntar ao usuário se ele deseja cadastrar mais uma pontuação para o critério ou se deseja voltar para a página de Exibição dos critérios de avaliação por nível.

RF21.12.5.1 Se o usuário clicar em “Cadastrar pontuação” o sistema já deve deixar selecionado o critério ao qual o usuário tinha escolhido e recomeçar o fluxo de acordo com o RF21.13.1

RF21.12.5.2 Se o usuário clicar que deseja voltar para a página de Exibição dos critérios de avaliação por nível, será redirecionado para a página selecionada.

RF21.12.6 A pontuação cadastrada deve ser inserida em uma lista.

RF21.13 Caso o usuário escolha um Subcritério deve clicar em um dos Critérios listados, e depois em algum dos subcritérios listados.

RF21.13.1 Após clicar no valor da lista escolhendo o Critério, e ter clicado em um Subcritério, deve ser habilitado o campo Título da Pontuação para digitar o texto.

RF21.13.2 Após o usuário informar o Título da Pontuação, deve habilitar o campo Valor da Pontuação.

RF21.13.3 Após o usuário digitar o valor da Pontuação, deve clicar em “Salvar pontuação” para guardar as informações.

RF21.13.4 Se o usuário não quiser Inserir o Título da Pontuação e o seu Valor, deve clicar no botão “Cancelar”, sendo redirecionado para a tela de listagem de Exibição dos critérios de avaliação por nível.

RF21.13.5 Após o usuário clicar em “Salvar pontuação” o sistema deve perguntar ao usuário se ele deseja cadastrar mais uma pontuação para o subcritério ou se deseja voltar para a página de Exibição dos critérios de avaliação por nível.

RF21.13.5.1 Se o usuário clicar em “Cadastrar pontuação” o sistema já deve deixar selecionado o subcritério ao qual o usuário tinha escolhido e recomeçar o fluxo de acordo com o RF21.14.1

RF21.13.5.2 Se o usuário clicar que deseja voltar para a página de Exibição dos critérios de avaliação por nível, será redirecionado para a página selecionada.

RF21.13.6 A pontuação cadastrada deve ser inserida em uma lista.

RF21.14 O sistema deve validar os campos da seguinte forma:

RF21.14.1. Nome do Critério: Campo somente letras com limite máximo de 60 caracteres, preenchimento obrigatório.

RF21.14.2 Nome do subcritério: Campo somente letras com limite máximo de 100 caracteres, preenchimento obrigatório.

RF21.14.3 Título da pontuação: Campo somente letras com limite máximo de 100 caracteres, preenchimento obrigatório.

RF21.14.4 Valor da pontuação: Campo somente números com até 3 caracteres, com valores maior ou igual a ZERO, preenchimento obrigatório.

**RF22 – Consultar critério de avaliação por nível**

RF22.1 Eu como Secretaria Executiva desejo visualizar os critérios de avaliação por nível.

RF22.2 Após o usuário estar logado, e clicar em “Secretaria Executiva” o sistema deve exibir o botão “Consultar critérios de avaliação por nível”.

RF22.3 Ao clicar em “Consultar critérios de avaliação por nível” o usuário será redirecionado para a tela de Exibição dos critérios de avaliação por nível.

RF22.4 O sistema deve listar todos os Critérios cadastrados no sistema.

RF22.5 Para o usuário visualizar um subcritério, ele deve selecionar um Critério.

RF22.5.1 Ao selecionar o critério deve ser carregada uma sublista de subcritérios.

RF22.6 Na tela de Exibição dos critérios de avaliação por nível, deve ser um exibido o botão “Pesquisar critério”.

RF22.7 O sistema deve permitir a busca de critério pelos campos:

* Nome do critério
* Identificação de número por critério

RF22.8 O sistema deve validar os seguintes campos:

RF22.8.1 Nome do critério: Campo somente letras com limite máximo de 60 caracteres.

RF22.8.2 Identificação de número por critério: Campo somente números com até 2 caracteres.

RF22.9 Nenhum dos campos de filtro deve aceitar valores em branco.

RF22.10 Após o usuário digitar o valor em um dos campos do RF22.6,  e clicar em “Filtrar” o sistema deve retornar os valores: Critério, Subcritério, Título da Pontuação, Valor da Pontuação, somente do valor pesquisado.

RF22.11 O sistema deve exibir o botão “Limpar filtro” para retornar à exibição de todos os Critério por critério de avaliação.

**RF23 – Alterar critério de avaliação por nível**

RF23.1 Eu como Secretaria Executiva desejo alterar um critério de avaliação por nível caso ocorra alguma alteração em uma Sessão Plenária ou se por um lapso eu errar.

RF23.2 Após o usuário estar logado, e clicar em “Secretaria Executiva” o sistema deve exibir o botão “Alterar critérios de avaliação por nível”.

RF23.3 Ao clicar em “Alterar critérios de avaliação por nível” o usuário será redirecionado para a tela de Exibição dos critérios de avaliação por nível.

RF23.4 O sistema deve listar todos os Critérios cadastrados no sistema.

RF23.5 O usuário deve selecionar um Critério para ser alterado.

RF23.6 Após o usuário selecionar um Critério, os campos: Critério, Subcritério, Título da Pontuação, Valor da Pontuação devem ser habilitados para digitar seus novos valores.

RF23.7 O sistema deve permitir a alteração de um critério através de uma busca de critério pelos campos:

* Nome do critério
* Identificação de número por critério

RF23.8 O sistema deve validar os seguintes campos:

RF23.8.1 Nome do critério: Campo somente letras com limite máximo de 60 caracteres.

RF23.80.2 Identificação de número por critério: Campo somente números com até 2 caracteres.

RF23.9 Nenhum dos campos de filtro deve aceitar valores em branco.

RF23.10 Após o usuário digitar um valor no Campo de busca de Critério, o sistema deve retornar o valor específico digitado.

RF23.11 Após o sistema retornar o valor filtrado,  o usuário deve clicar em “Editar Critério” e  deve ser habilitado os campos: Critério, Subcritério, Título da Pontuação, Valor da Pontuação, para digitar seus novos valores.

RF23.12 O sistema não deve permitir a alteração dos valores de identificação exclusivas que são geradas automaticamente pelo sistema (RF21.4.2 e RF21.7.2). 

R23.13 Após o usuário digitar os novos valores ele deve clicar em Salvar para efetivar as alterações.

RF23.14 Se o usuário não quiser alterar, deve clicar no botão Cancelar e a alteração não será feita, sendo redirecionado para a página anterior.

**RF24 – Cadastrar PDC**

RF24.1 Eu como Secretaria Executiva desejo cadastrar um PDC no sistema com os seguintes dados:

* Nome do PDC
* Nome do subPDC
* Identificação do subPDC
* Meta
* Ação
* Área de abrangência
* Prioridade de execução
* Executor da ação (segmento)
* Executor da ação (nome da entidade ou órgão)
* Recursos financeiro
* Fonte

RF24.2 Após logar no sistema, o usuário deve ser redirecionado para a página inicial do Sistema e ao clicar em “Secretaria Executiva” o sistema deve exibir no menu o botão “Cadastrar PDC”.

RF24.3 Ao clicar em “Cadastrar PDC” o usuário será redirecionado para a tela de Exibição dos PDC’s.

RF24.4 O usuário deve clicar no botão “Cadastrar PDC”.

RF24.4.1 O campo Nome do PDC deve ser habilitado para digitar o texto.

RF24.4.2 O PDC deve receber uma identificação única e exclusiva, começando pelo número 1 (um) e crescendo em ordem crescente conforme forem inseridos novos critérios. Exemplo: 1. GDA.

RF24.4.3 O usuário deve clicar em “Salvar PDC” para guardar as informações.

RF24.4.3.1 Após o usuário clicar em “Salvar PDC” será redirecionado para a tela de listagem de Exibição dos PDC’s.

RF24.4.3.2 O PDC cadastrado deve ser inserido em uma lista.

RF24.4.3.3 Se o usuário não quiser Inserir um novo PDC, deve clicar no botão “Cancelar”, sendo redirecionado para a tela de listagem de Exibição dos PDC’s.

RF24.5 Após o usuário cadastrar um PDC, ele deve cadastrar um subPDC. 

RF24.6 O usuário deve clicar em um dos PDCs listados.

RF24.7 Após escolher um dos PDC’s cadastrados, o sistema deve perguntar ao usuário a qual PDC ele pertence, criando uma árvore na estrutura PDC, subPDC.

RF24.7.1 Após clicar no valor da lista escolhendo o PDC, deve ser habilitado o campo Nome do subPDC para digitar o texto.
RF24.7.2 Este subPDC deverá receber uma identificação sendo digitada um valor pelo usuário. Exemplo: 1.2.

RF24.8 Após o usuário informar a identificação numeral do subPDC devem ser habilitados os campos: Meta, Ação, Nome da área de abrangência, Prioridade de execução, Executor da ação (segmento), Executor da ação (nome da entidade ou órgão), Recursos financeiro, Fonte.

RF24.9 O sistema deve validar os campos da seguinte forma:

RF24.9.1. Nome do PDC: Campo somente letras com limite máximo de 30 caracteres, preenchimento obrigatório.

RF24.9.2 Nome do subPDC: Campo somente letras com limite máximo de 50 caracteres, preenchimento obrigatório.

RF24.9.3 Identificação do subPDC: Campo somente números decimais, preenchimento obrigatório.

RF24.9.4 Meta: Campo de texto com limite máximo de 1.000 caracteres, preenchimento obrigatório.

RF24.9.5 Ação: Campo de texto com limite máximo de 1.000 caracteres, preenchimento obrigatório.

RF24.9.6 Área de abrangência: Campo de texto com limite máximo de 30 caracteres, preenchimento obrigatório.

RF24.9.7 Prioridade de execução: Exibir uma lista com todos os PDCs cadastrado, permitindo a inserção de mais de um PDC para um subPDC, preenchimento obrigatório.

RF24.9.8 Executor da ação (segmento): Campo de texto com limite máximo de 30 caracteres, preenchimento obrigatório.

RF24.9.9 Executor da ação (nome da entidade ou órgão): Campo de texto com limite máximo de 30 caracteres, preenchimento obrigatório.

RF24.9.10 Recursos financeiro: Campo somente números decimais, preenchimento obrigatório.

RF24.9.11 Fonte: Campo de texto com limite máximo de 30 caracteres, preenchimento obrigatório.

RF24.10 O usuário deve clicar em “Salvar subPDC” para guardar as informações.

RF24.10.1 Após o usuário clicar em “Salvar subPDC” será redirecionado para a tela de listagem de Exibição dos PDCs.

RF24.11 Os subPDCs devem ser sempre inseridos ao final da lista de PDC.

RF24.12 Se o usuário não quiser Inserir um novo subPDC, deve clicar no botão “Cancelar”, será redirecionado para a tela de listagem de Exibição dos PDC’s.

**RF25 – Consultar PDC**

RF25.1 Eu como Secretaria Executiva desejo visualizar os PDCs inseridos no sistema.

RF25.2 Após o usuário estar logado, e clicar em “Secretaria Executiva” o sistema deve exibir o botão “Consultar PDC”.

RF25.3 Ao clicar em “Consultar PDC” o usuário será redirecionado para a tela de Exibição dos PDCs.

RF25.4 O sistema deve listar todos PDCs cadastrados no sistema.

RF25.5 Para o usuário visualizar um subPDC, ele deve selecionar um PDC.

RF25.5.1 Ao selecionar o PDC deve ser carregada uma sublista de subPDCs.

RF25.6 Na tela de Exibição dos subPDCs, deve ser um exibido o botão “Pesquisar PDC”.

RF25.7 O sistema deve permitir a busca de critério pelos campos:

* Nome do PDC
* Identificação de número por PDC

RF25.8 O sistema deve validar os seguintes campos:

RF25.8.1 Nome do PDC: Campo somente letras com limite máximo de 60 caracteres.

RF25.8.2 Identificação de número por PDC: Campo somente números com até 5 caracteres.

RF25.9 Nenhum dos campos de filtro deve aceitar valores em branco.

RF25.10 Após o usuário digitar o valor em um dos campos do RF25.7,  e clicar em “Filtrar” o sistema deve retornar os valores: Nome do PDC, Nome do subPDC, Identificação do subPDC, Meta, Ação,  área de abrangência, Prioridade de execução, Executor da ação (segmento), Executor da ação (nome da entidade ou órgão), Recursos financeiro, Fonte, somente do valor pesquisado.

RF25.11 O sistema deve exibir o botão “Limpar filtro” para retornar à exibição de todos os PDCs.

**RF26 – Alterar PDC**

RF26.1 Eu como Secretaria Executiva desejo alterar um PDC caso ocorra alguma alteração em uma Sessão Plenária ou se por um lapso eu errar.

RF26.2 Após o usuário estar logado, e clicar em “Secretaria Executiva” o sistema deve exibir o botão “Alterar PDC”.

RF26.3 Ao clicar em “Alterar PDC” o usuário será redirecionado para a tela de Exibição dos PDCs.

RF26.4 O sistema deve listar todos os PDCs cadastrados no sistema.

RF26.5 O usuário deve selecionar um PDC para ser alterado.

RF26.6 Após o usuário selecionar um PDC, os campos: Nome do PDC, Nome do subPDC, Identificação do subPDC, Meta, Ação,  área de abrangência, Prioridade de execução, Executor da ação (segmento), Executor da ação (nome da entidade ou órgão), Recursos financeiro, Fonte devem ser habilitados para digitar seus novos valores.

RF26.7 O sistema deve permitir a alteração de um PDC através de uma busca de PDC pelos campos:

* Nome do PDC
* Identificação de número por PDC

RF26.8 O sistema deve validar os seguintes campos:

RF26.8.1 Nome do PDC: Campo somente letras com limite máximo de 60 caracteres.

RF26.8.2 Identificação de número por PDC: Campo somente números com até 5 caracteres.

RF26.9 Nenhum dos campos de filtro deve aceitar valores em branco.

RF26.10 Após o usuário digitar um valor no Campo de busca de PDC, o sistema deve retornar o valor específico digitado.

RF26.11 Após o sistema retornar o valor filtrado,  o usuário deve clicar em “Editar PDC” e  deve ser habilitado os campos: Nome do PDC, Nome do subPDC, Identificação do subPDC, Meta, Ação,  área de abrangência, Prioridade de execução, Executor da ação (segmento), Executor da ação (nome da entidade ou órgão), Recursos financeiro, Fonte.

RF26.12 O sistema não deve permitir a alteração dos valores de identificação exclusivas que são geradas automaticamente pelo sistema (RF24.4.2).
 
R26.13 Após o usuário digitar os novos valores ele deve clicar em Salvar para efetivar as alterações.

RF26.14 Se o usuário não quiser alterar, deve clicar no botão Cancelar e a alteração não será feita, sendo redirecionado para a página anterior.

**RF27 – Cadastrar proposta**

RF27.1 Eu como Secretaria Executiva desejo cadastrar uma proposta no sistema com os seguintes dados:

* Nome da instituição
* Nome do Projeto
* Termo de Referência
* Cronograma Físico Financeiro
* Planilha de Orçamento
* Ficha Resumo
* SubPDC
* Tipo de proposta

RF27.2 Após logar no sistema, o usuário deve ser redirecionado para a página inicial do Sistema e ao clicar em “Secretaria Executiva” o sistema deve exibir no menu o botão “Cadastrar proposta”.

RF27.3 Ao clicar em “Cadastrar proposta”, o usuário será redirecionado para a tela de preenchimento de informações.

RF27.4 O sistema deve validar os campos da seguinte forma:

RF27.4.1 Nome da instituição: Exibir para o usuário em forma de lista todos os nomes de instituições cadastrados no sistema, exigir preenchimento obrigatório de no mínimo e no máximo um nome de instituição.

R27.4.2 Nome do Projeto: Campo somente letras com limite máximo de 100 caracteres, preenchimento obrigatório.

RF27.4.3 Termo de Referência: Campo upload, aceitando apenas extensão PDF, preenchimento obrigatório.

RF27.4.4 Cronograma Físico Financeiro: Campo upload, aceitando apenas extensão XLS, preenchimento obrigatório.

RF27.4.5 Planilha de Orçamento: Campo upload, aceitando apenas extensão XLS, preenchimento obrigatório.

RF27.4.6 Ficha resumo: Campo upload, aceitando apenas extensão XLS, preenchimento obrigatório.

RF27.4.7 Subpdc: Campo que carrega uma lista com todos os subPDCs cadastrados no sistema, preenchimento obrigatório de no mínimo e no máximo um valor.

RF21.4.8 Tipo de proposta: O sistema deve exibir um campo checkbox com os seguintes valores: Estudos; Projetos; Serviços; Obras, preenchimento obrigatório de no mínimo um valor.

RF27.5 Quando o usuário clicar em Cadastrar após inserir todas as informações obrigatórias, o sistema deve exibir a mensagem “Cadastro de proposta efetuado com sucesso”.

RF27.6 Se o usuário não quiser cadastrar, deve clicar no botão Cancelar e o cadastro não será efetuado, sendo redirecionado para a página anterior.

**RF28 – Consultar proposta **

RF28.1 Eu como Secretaria Executiva desejo visualizar todas as propostas cadastradas no sistema.

RF28.2 Após o usuário estar logado, e clicar em “Secretaria Executiva” o sistema deve exibir o botão “Consultar propostas”.

RF28.3 Ao clicar em “Consultar propostas” o usuário será redirecionado para a tela de Exibição das propostas.

RF28.4 O sistema deve listar todas as propostas cadastradas no sistema.

RF28.5 Para o usuário visualizar uma proposta, ele deve clicar em uma Proposta que será agrupada por nome da Instituição.

RF28.5.1 Ao selecionar uma Instituição deve ser carregada uma sublista com as informações dos campos do RF27.1.

RF28.5.2 Para os campos upload de PDF e XLS deve ser exibido o nome do arquivo, e ao o usuário clicar ele deve ser baixado pelo navegador.

RF28.6 Na tela de Exibição das propostas, deve ser um exibido o botão “Pesquisar proposta”.

RF28.7 O sistema deve permitir a busca de proposta pelo campo:

* Nome da instituição 

RF28.8 O sistema deve validar o seguinte campo:

RF28.8.1 Nome da instituição: Exibir em forma de lista todos as instituições cadastradas no sistema.

RF28.9 O campo de filtro não pode aceitar valores em branco.

RF28.10 Após o usuário digitar o valor do campo do RF28.7,  e clicar em “Filtrar” o sistema deve retornar os valores do R727.1.

RF28.11 O sistema deve exibir o botão “Limpar filtro” para retornar à exibição de todas as propostas.

**RF29 – Alterar proposta**

RF29.1 Eu como Secretaria Executiva desejo alterar uma proposta cadastrada no sistema quando por um lapso eu anexar um arquivo que não pertence a proposta ou algum texto em divergência.

RF29.2 Após o usuário estar logado, e clicar em “Secretaria Executiva” o sistema deve exibir o botão “Alterar proposta”.

RF29.3 Ao clicar em “Alterar proposta” o usuário será redirecionado para a tela de Exibição das propostas.

RF29.4 O sistema deve listar todas as propostas no sistema.

RF29.5 O usuário deve selecionar uma proposta para ser alterada.

RF29.6 Após o usuário selecionar uma proposta, os campos: Nome do Proponente, CNPJ, Nome do Projeto, Tipo de proponente, Termo de Referência, Cronograma Físico Financeiro, Planilha de Orçamento, Ficha Resumo devem ser habilitados para digitar ou anexar informações e arquivos.

RF29.7 O sistema deve permitir a alteração de uma proposta através do campo:

* Nome da instituição

RF29.8 O sistema deve validar o seguinte campo:

RF29.8.1 Nome da instituição: Exibir em forma de lista todos as instituições cadastradas no sistema.

RF29.9 O campo de filtro não pode aceitar valores em branco.

RF29.10 Após o usuário digitar um valor no Campo de busca da Proposta, o sistema deve retornar o valor específico digitado.

RF29.11 Após o sistema retornar o valor filtrado,  o usuário deve clicar em “Editar Proposta” e  deve ser habilitado os campos: Nome da instituição, Nome do Projeto, Termo de Referência, Cronograma Físico Financeira, Planilha de Orçamento, Ficha Resumo, SubPDC, para digitar ou anexar seus novos valores.

R29.12 Após o usuário digitar ou anexar os novos valores ele deve clicar em Salvar para efetivar as alterações.

RF29.13 Se o usuário não quiser alterar, deve clicar no botão Cancelar e a alteração não será feita, sendo redirecionado para a página anterior.

**RF30 – Alterar dados cadastrais -  Avaliador**

RF30.1 Eu como Avaliador desejo alterar dados do meu cadastro caso eles sejam modificados.

RF30.2 Após o usuário estar logado, e clicar em “Meus Dados” o sistema deve exibir o botão “Alterar dados cadastrais”.

RF30.3 Ao clicar em “Alterar dados cadastrais” o usuário será redirecionado para a tela de Exibição dos dados atuais.

RF30.4 Após a página carregar, os campos: Nome, Sobrenome, CPF, Data de nascimento, Telefone Celular, E-mail devem ser habilitados para digitar os novos valores. 

RF30.5 O sistema deve validar os seguintes campos:

RF30.5.1. Nome: Campo somente letras com limite máximo de 30 caracteres.

RF30.5.2 Sobrenome: Campo somente letras com limite máximo de 255 caracteres.

RF30.5.3 CPF: Campo com somente números e validação de 11 dígitos e verificar se o CPF digitado é valido, e exibir a máscara para CPF.

RF30.5.4 Data de nascimento: Campo no formato dd/mm/yyyy com exibição de máscara e validar para ser aceito somente números.

RF30.5.5 Telefone Celular: Campo somente números com tamanho de 11 caracteres, com formatação de máscara (XX) XXXXX-XXXX.

RF30.5.6 E-mail: Campo com letras e números, verificação para saber se o e-mail digitado está  no padrão correto.

R30.7 Após o usuário digitar os novos valores ele deve clicar em Salvar para efetivar as alterações.

RF30.18 Se o usuário não quiser alterar, deve clicar no botão Cancelar e a alteração não será feita, sendo redirecionado para a página anterior.

**RF31 – Cadastrar instituição**

RF31.1 Eu como Secretaria Executiva desejo cadastrar uma Instituição no sistema com os seguintes dados:

* Nome da instituição
* Tipo de instituição

RF31.2 Após logar no sistema, o usuário deve ser redirecionado para a página inicial do Sistema e ao clicar em “Secretaria Executiva” o sistema deve exibir no menu o botão “Cadastrar instituição”.

RF31.3 Ao clicar em “Cadastrar instituição”, o usuário será redirecionado para a tela de preenchimento de informações.

RF31.4 O sistema deve validar os campos da seguinte forma:

RF31.4.1. Nome da instituição: Campo texto com limite máximo de 200 caracteres, preenchimento obrigatório.

RF31.4.2 Tipo de instituição: Exibir para o usuário em forma de lista os valores: 

* Municípios e entidades municipais
* Órgãos e entidades estaduais
* Entidades da sociedade civil sem finalidades lucrativas
* Usuários de recursos hídricos com finalidades lucrativas

RF31.4.2.1 O sistema deve exigir preenchimento obrigatório de no mínimo um e no máximo um tipo de instituição.

RF31.5 Quando o usuário clicar em Cadastrar após inserir todas as informações obrigatórias, o sistema deve exibir a mensagem “Cadastro de instituição efetuada com sucesso”.

RF31.6 Se o usuário não quiser cadastrar, deve clicar no botão Cancelar e o cadastro não será efetuado, sendo redirecionado para a página anterior.

**RF32 – Consultar Instituição**

RF32.1 Eu como Secretaria Executiva desejo visualizar todas as instituições cadastradas no sistema.

RF32.2 Após o usuário estar logado, e clicar em “Secretaria Executiva” o sistema deve exibir o botão “Consultar instituições”.

RF32.3 Ao clicar em “Consultar instituições” o usuário será redirecionado para a tela de Exibição das Instituições.

RF32.4 O sistema deve listar todas as instituições cadastradas no sistema.

RF32.5 Na tela de Exibição das instituições, deve ser um exibido o botão “Pesquisar instituição”.

RF32.6 O sistema deve permitir a busca de instituição pelos campos:

* Nome da instituição
*  Tipo de instituição

RF32.7 O sistema deve validar os seguintes campos:

RF32.7.1 Nome da instituição: Campo texto com limite máximo de 200 caracteres.

RF32.7.2 Tipo de instituição: Exibir em lista todas as instituições cadastradas.

RF32.8 Nenhum dos campos de filtro deve aceitar valores em branco.

RF32.9 Após o usuário digitar o valor em um dos campos do RF32.7,  e clicar em “Filtrar” o sistema deve retornar os valores: Nome da instituição, Tipo de instituição.

RF32.10 O sistema deve exibir o botão “Limpar filtro” para retornar à exibição de todas as instituições.

**RF33 – Alterar instituição**

RF33.1 Eu como Secretaria Executiva desejo alterar uma instituição caso ocorra alguma divergência no cadastro.

RF33.2 Após o usuário estar logado, e clicar em “Secretaria Executiva” o sistema deve exibir o botão “Alterar instituição”.

RF33.3 Ao clicar em “Alterar instituição” o usuário será redirecionado para a tela de Exibição das Instituições.

RF33.4 O sistema deve permitir a alteração de uma instituição através dos campos:

* Nome da instituição
* Tipo de instituição

RF33.5 O sistema deve validar os seguintes campos:

RF33.5.1 Nome da instituição: Campo texto com limite máximo de 200 caracteres.

RF33.5.2 Tipo de instituição: Exibir em lista todas as instituições cadastradas.

RF33.6 Nenhum dos campos de filtro deve aceitar valores em branco.

RF33.7 Após o usuário digitar um valor no Campo de busca da instituição, o sistema deve retornar o valor específico digitado.

RF33.8 Após o sistema retornar o valor filtrado,  o usuário deve clicar em “Editar instituição” e  deve ser habilitado os campos: Nome da instituição, Tipo de instituição.

R33.9 Após o usuário digitar os novos valores ele deve clicar em Salvar para efetivar as alterações.

RF33.10 Se o usuário não quiser alterar, deve clicar no botão Cancelar e a alteração não será feita, sendo redirecionado para a página anterior.

 
# **Requisitos Não Funcionais**

RNF01 O sistema deve ser compatível com os navegadores Google Chrome e Mozila Firefox.

RNF02 O sistema deve ser desenvolvido na linguagem Java, utilizando Java EE.

RNF03 O sistema deve utilizar o banco de dados MySQL.

RFN04 O sistema deve usar protocolos de criptografia projetados para internet.

RFN05. O sistema estará disponível pelo menos 99,7% do tempo em dias de semana entre 06:00 e meia-noite e pelo menos 99,95% entre 16h e 18h.

RFN06. O sistema deve garantir a integridade das informações.

RNF07. O sistema de validar seus respectivos acessos para que cada usuário só veja informações ao qual ele é escalado.

RNF08. O sistema deve no máximo demorar até 3 minutos para enviar o login/senha por e-mail para os usuários.

RNF09. A senha deve ser gravada criptografada no Banco de Dados no padrão hash.







