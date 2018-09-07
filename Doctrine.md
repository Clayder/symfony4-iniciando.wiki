
# Comandos

**Instalando:** `composer req doctrine maker`

**Criando entidades:** `php bin/console make:entity Produto`

**Migrations:**
*     php bin/console doctrine:migrations:diff
	* Cria um arquivo de migração 

*     php bin/console doctrine:migrations:migrate
	* Cria as tabelas no banco de dados.

