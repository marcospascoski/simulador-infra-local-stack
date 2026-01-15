# 🚀 Tutorial Docker Swarm + Portainer + Traefik no Windows

Este guia descreve passo a passo como instalar o **Docker Desktop no Windows**, inicializar o **Docker Swarm**, criar redes **overlay**, e realizar o **deploy do Portainer**, organizando todos os comandos para facilitar o uso em simulação local de infra estrutura.

---

## 1️⃣ Instalar o Docker Desktop no Windows

Faça o download e instalação do Docker Desktop através do link oficial:

🔗 https://docs.docker.com/desktop/setup/install/windows-install/

### Requisitos importantes
- Windows 10 ou superior
- WSL2 habilitado
- Virtualização ativada na BIOS

Após a instalação, **reinicie o computador** se solicitado.

---

## 2️⃣ Obter o IP da máquina Docker Desktop

Esse IP será usado para inicializar o Swarm e permitir a comunicação entre os nós.

Execute o comando abaixo:

```bash
docker run --rm alpine sh -c "ip route | grep default | cut -d' ' -f3"
```

📌 Exemplo de saída:
```
172.17.0.1
```

> Guarde esse IP — ele será usado nos próximos passos.

---

## 3️⃣ Inicializar o Docker Swarm

Utilize o IP obtido no passo anterior:

```bash
docker swarm init --advertise-addr=172.17.0.1
```

Se o Swarm for iniciado corretamente, o Docker exibirá um **token de join**.

---

### 4️⃣ Ver token atual de worker

```bash
docker swarm join-token worker
```

---

## 5️⃣ Criar rede overlay para o Traefik

O Traefik precisa de uma rede overlay compartilhada entre os serviços.

```bash
docker network create --driver=overlay traefik_public
```

📌 Alternativa: essa rede também pode ser criada via **Portainer**.

---

## 6️⃣ Criar rede overlay para o Portainer Agent

Essa rede é utilizada para comunicação segura do Portainer com os nós do Swarm.

```bash
docker network create --driver=overlay agent_network
```

---

## 7️⃣ Deploy do Portainer no Docker Swarm

Com o arquivo `portainer.yaml` criado e configurado, execute:

```bash
docker stack deploy -c portainer.yaml portainer
```

Isso criará os serviços do Portainer dentro do Swarm.

---

## 8️⃣ Verificar redes Docker

Para listar todas as redes disponíveis:

```bash
docker network ls
```

---

## 9️⃣ Remover redes Docker

Caso precise remover uma rede específica:

```bash
docker network rm <nome-da-rede>
```

⚠️ A rede não pode estar sendo usada por nenhum serviço ativo.

---

## 🔟 Remover stack do Portainer

Para remover completamente o Portainer do Swarm:

```bash
docker stack rm portainer
```

---

## ✅ Checklist rápido

- [ ] Docker Desktop instalado
- [ ] IP do Docker identificado
- [ ] Swarm inicializado
- [ ] Redes overlay criadas
- [ ] Portainer deployado

---

📘 **Dica**: 
Acessar o portainer http://localhost:9000/ e configurar o usuário admin.
apos fazer login, 
clique em stacks/botão add stack.
upload/Select file encontre a stacks .yml
na pasta do projeto ex: traefik, postgres, sqlserve 
clique no botão Deploy the stack


