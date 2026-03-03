# Ol-Mundo
Meu Primeiro Repositório

PRIMEIROS PASSOS PARA MEXER NO GITHUB
=====================================

1. Criar sua conta no GitHub
----------------------------
- Acesse https://github.com
- Clique em "Sign up"
- Crie usuário, e-mail e senha
- Confirme o e-mail
- Personalize o perfil (opcional)

Por que isso importa:
Sua conta será o local onde seus repositórios ficarão armazenados e onde você poderá colaborar com outras pessoas.

2. Instalar e configurar o Git no computador
--------------------------------------------
- Baixe o Git em: https://git-scm.com
- Instale com as opções padrão
- Abra o terminal e configure:

git config --global user.name "Seu Nome"
git config --global user.email "seuemail@exemplo.com"

Por que isso importa:
Essas informações aparecem nos commits e identificam você como autor das mudanças.

3. Criar um repositório local
-----------------------------
mkdir meu-projeto
cd meu-projeto
git init

O que isso faz:
- Cria uma pasta para o projeto
- Inicializa o Git dentro dela

4. Criar arquivos e fazer o primeiro commit
-------------------------------------------
Crie um arquivo, por exemplo show.py, e depois:

git add show.py
git commit -m "Adiciona programa de verificação de idade"

O que isso faz:
- git add prepara o arquivo para ser registrado
- git commit registra a mudança no histórico do projeto

5. Criar um repositório no GitHub
---------------------------------
- No GitHub, clique em "New Repository"
- Dê um nome (ex.: meu-projeto)
- NÃO marque a opção de criar README
- Clique em "Create Repository"

6. Conectar o repositório local ao GitHub
-----------------------------------------
git remote add origin https://github.com/SeuUsuario/NomeDoRepositorio.git
git branch -M main
git push -u origin main

O que isso faz:
- Conecta seu projeto local ao repositório remoto
- Define a branch principal como main
- Envia seus arquivos para o GitHub

7. Atualizar e sincronizar seu projeto
--------------------------------------
Para enviar novas mudanças:
git push

Para baixar mudanças do GitHub:
git pull

8. Código Python de exemplo (show.py)
-------------------------------------
# Sistema simples de cadastro e verificação de idade para entrada no show

print("=== Sistema de Entrada no Show ===")

nome = input("Digite seu nome: ")
idade = int(input("Digite sua idade: "))

print("\n=== Resultado ===")
print(f"Nome cadastrado: {nome}")
print(f"Idade informada: {idade} anos")

if idade >= 18:
    print("Entrada permitida! Aproveite o show!")
else:
    print("Entrada negada. Você precisa ter pelo menos 18 anos.")

9. Como enviar o arquivo show.py para o GitHub
----------------------------------------------
git status
git add show.py
git commit -m "Adiciona programa de verificação de idade"
git push

10. Conferir no GitHub
----------------------
- Abra seu repositório no GitHub
- Atualize a página
- O arquivo show.py deve aparecer lá
