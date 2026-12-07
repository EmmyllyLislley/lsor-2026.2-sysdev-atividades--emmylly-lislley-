### Aula 02 – Gerenciamento de Usuários, Grupos e Permissões no Linux

* *Objetivo da aula:*
  Aprender a criar usuários e grupos no Linux, configurar permissões de acesso a diretórios e arquivos e realizar testes de acesso entre diferentes usuários.

1. Criação dos usuários

Criar os quatro usuários utilizando o comando adduser:

bash
sudo adduser fulano
sudo adduser cicrano
sudo adduser beltrano
sudo adduser novato


Verificar os usuários criados:

bash
tail -n 4 /etc/passwd


Resultado esperado: os usuários fulano, cicrano, beltrano e novato devem aparecer no arquivo de usuários do sistema.

2. Criação do grupo devs

Criar o grupo:

bash
sudo groupadd devs


Adicionar os usuários ao grupo:

bash
sudo usermod -aG devs fulano
sudo usermod -aG devs cicrano
sudo usermod -aG devs beltrano


Verificar os membros:

bash
grep '^devs:' /etc/group


Resultado esperado: fulano, cicrano e beltrano pertencem ao grupo devs. O usuário novato não pertence a esse grupo.

3. Criação do diretório compartilhado

Criar o diretório do projeto:

bash
sudo mkdir -p /srv/projeto


Verificar as permissões iniciais:

bash
ls -ld /srv/projeto


Inicialmente, o diretório pertence ao usuário root e ao grupo root.

4. Alteração do proprietário e grupo

Executar:

bash
sudo chown administrador /srv/projeto
sudo chgrp devs /srv/projeto


Verificar:

bash
ls -ld /srv/projeto


Resultado esperado: o proprietário será administrador e o grupo associado será devs.

5. Configuração das permissões

Aplicar a permissão 770:

bash
sudo chmod 770 /srv/projeto


Verificar:

bash
ls -ld /srv/projeto


Permissões esperadas:

text
drwxrwx--- administrador devs /srv/projeto


O proprietário e os membros do grupo podem ler, escrever e acessar o diretório. Os demais usuários não possuem permissões.

6. Criação e configuração do arquivo

Criar o arquivo:

bash
echo "Especificacao tecnica do roteador de borda" | sudo tee /srv/projeto/config_redes.txt


Definir proprietário e grupo:

bash
sudo chown administrador:devs /srv/projeto/config_redes.txt


Aplicar permissões:

bash
sudo chmod 660 /srv/projeto/config_redes.txt


Verificar:

bash
ls -l /srv/projeto/config_redes.txt


Resultado esperado: o proprietário e os membros do grupo devs podem ler e modificar o arquivo. Os demais usuários não possuem acesso.

7. Teste de acesso com o usuário fulano

Alternar para o usuário:

bash
su - fulano


Acessar o diretório:

bash
cd /srv/projeto
ls -l


Adicionar um comentário ao arquivo:

bash
echo "Revisado por Fulano" >> config_redes.txt
cat config_redes.txt


Resultado esperado: fulano consegue acessar o diretório e modificar o arquivo porque pertence ao grupo devs.

Retornar ao administrador:

bash
exit

8. Teste de acesso com o usuário novato

Alternar para o usuário:

bash
su - novato


Tentar acessar o diretório:

bash
cd /srv/projeto


Tentar listar os arquivos:

bash
ls -l /srv/projeto


Resultado esperado: o sistema apresenta a mensagem Permission denied, pois novato não pertence ao grupo devs e não possui permissões de acesso.

Retornar ao administrador:

bash
exit

9. Exercício de fixação – Grupo financeiro
a) Criar o grupo
bash
sudo groupadd financeiro

b) Adicionar usuários ao grupo
bash
sudo usermod -aG financeiro cicrano
sudo usermod -aG financeiro beltrano

c) Criar o diretório
bash
sudo mkdir -p /srv/financeiro

d) Definir proprietário e grupo
bash
sudo chown administrador:financeiro /srv/financeiro

e) Configurar permissões
bash
sudo chmod 770 /srv/financeiro

f) Criar e configurar o arquivo de teste
bash
sudo touch /srv/financeiro/relatorio.txt
sudo chown administrador:financeiro /srv/financeiro/relatorio.txt
sudo chmod 660 /srv/financeiro/relatorio.txt

g) Testar o acesso

Resultado esperado:

Cicrano deve conseguir acessar o diretório e modificar o relatório.
Beltrano também deve conseguir acessar e modificar o arquivo.
Fulano e novato devem receber Permission denied.
10. Conclusão

Nesta aula, foram estudados os comandos de criação de usuários e grupos, alteração de proprietário e grupo de arquivos e configuração de permissões no Linux.

Os testes demonstraram como as permissões ajudam a controlar o acesso aos diretórios e arquivos, garantindo que somente os usuários autorizados possam consultar ou modificar informações.

Comandos principais aprendidos
Comando	Função
adduser	Criar usuários
groupadd	Criar grupos
usermod	Modificar usuários e grupos
mkdir	Criar diretórios
chown	Alterar proprietário
chgrp	Alterar grupo
chmod	Alterar permissões
ls -l	Listar arquivos e permissões
grep	Pesquisar informações
su	Alternar entre usuários
