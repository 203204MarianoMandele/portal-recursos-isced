
# Portal Académico Oficial - ISCED-Huíla

 
## Elementos do Grupo
1. Mariano Nangolo Nambalo Mandele (Estudante A)
2. Florinda Nangombe Massarico (Estudante B)
3. Beatriz Simba Cadula  (Estudante C)
                                 Descrição dos Passos utilizados pelo estudante A
_________________________________________________________________________________________________________________________________________
                                                       Configuração Inicial com o Git Bash
1.Passo: Trabalho com o Git Bash. Utilizou-se os comandos git confing --global user.name "203204MarianoMandele" para a configuração do nome do usuário;
2.Passo: Utilizou-se o comando git confing --global user.email "203204@isced-hula.edu.ao" para a configuração do email;
3.Passo: Utilização do comando git config --list para visualização de todas as configurações do git existente no computador. A partir dela consegui constatar as alterações feitas (nome do usuário, email).
_________________________________________________________________________________________________________________________________________
                                               Criação de um novo repositório (portal-recursos-isced)
1.Nesta etapa, seguiram-se os seguintes procedimentos: acessou-se o GitHub através do link (https://github.com) e criou-se o repositório protal-recursos-isced sem inicializar o README e depois copiou-se o link do endereço HTTPS;

2.No git Bash utilizou-se o comando mkdir portal-recursos-isced para criar o directório ou pasta com o nome portal-rescuros-isced, depois usou-se o comando cd portal-recursos-isced para aceder a pasta. E usou-se o comando git init para inicializar o repositório;

3. Definição da bash principal através do comando git branch -M main. Após isso, procedeu-se com a criação de apresentação dos ficheiros de inlusão e exclusão, por meio dos comandos: echo "# Portal de Recursos Digitais - ISCED-Huíla" > README.md
echo -e "*.tmp\n*.log\n.DS_Store\nThumbs.db" > .gitignore;

4.Abriu-se o ficheiro README.md no editor de texto (notpad++) e adicionou-se os nomes completos dos quatros elementos do grupo. De seguida, registou-se a primeira versão e enviou-se no GitHub através dos seguintes comandos: 
##Git status para verificar quais ficheiros foram criados, quais ficheiros ainda não foram adicionados e quais alterações estavam pendentes de serem guardadas. Usou-se o comando git add README.nd .gitignore para adicionar o README.md (ficheiro de apresentação) e .gitignore (ficheiros com regras de exclusão). Ulitização do comando git commit -m "Estrutura inicial do projecto com README e .gitignore para registar a primeira versão no historico do github;

5. Ligação do projecto local ao GitHub através do comando git remote add origin https://github.com/203024MarianoMandele/portal-recursos-isced.git e por ultimo usou-se o comando git push -u origin main para enviar os ficheiros e o commit do repositório local para o Github.
_________________________________________________________________________________________________________________________________________
                                                           Revisão de Código e Pull Requests no GitHub
Neste quesito, procedeu-se com a revisão entre pares ou seja, o carregamento de ficheiros dos estudantes B e C. E, um breve comentário dos ficheiros. Após isso confirmou-se a margem.
Sequentemente, regressou-se a branch principal a partir para proceder com a sincronização local. Utilizaram-se os seguintes comandos:
git switch main (para mudar o ambiente de trabalho para a branch principal);
git pull origin main (permitiu fazer a ligação para o repositório remoto do git hub);
ls -la # Confirme que README.md, .gitignore, disciplinas.json e guia-estudante.md para verificação dos ficheiros em destaque.

_________________________________________________________________________________________________________________________________________                                                            Simulação e Resolução de um Conflito de Merge
Acessou-se a Branch principal e alterou-se a linha do ficheiro README.md para
«# Portal Académico Oficial - ISCED-Huíla», e posteriormente fez-se o commit e o envio com o git push origin main.

    
                                                            
