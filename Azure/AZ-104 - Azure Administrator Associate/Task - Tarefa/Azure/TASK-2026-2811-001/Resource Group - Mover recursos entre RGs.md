# 🎫 CHAMADO : Mover recursos (VM) do RG HML para PRD.

* Número do chamado: TASK-2026-2811-001
* Categoria: Azure | Mover Recursos
* Serviço: Azure
* Tipo de solicitação: Mover Recursos
* Prioridade: Média
* Solicitante: IT Infraestructure
* Equipe responsável: Suporte Técnico
* Status: 

    ```
    ☑ Em análise
    ☐ Em implementação
    ☐ Aguardando validação
    ☐ Concluído
    ```

# 1. 📌 Descrição.

* Movimentar a máquina virtual que está no Resource Group **rg-ti-dev-hml** para **rg-ti-dev-prd**

    <img src="./img/01.png" width="700">

# 2. 📝 Atendimento | 📸 Evidências.

* No resource group **rg-ti-dev-hml** que está a máquina virtual, foi selecionado todos os recursos da VM > *tres pontos* "**...**" > Move > Move to another resorce group.

    <img src="./img/02.png" width="700">

    * Em **Source + target** na opção **Target > Subscription > Resource Group, foi selecionado o RG de destino **rg-ti-dev-prd**.

        <img src="./img/03.png" width="600">

    * Em **Resources to Move** aguarde a validação do sistema.

        <img src="./img/04.png" width="600">

    * Em **Review** marque a opção "*I understand that tools and scripts associated with moved resources will not work until I update them to use new resource ID*".

        <img src="./img/05.png" width="600">

    * Aguarde os recursos serem movimentados para o RG PRD.

        <img src="./img/06.png" width="600">

* O Resource Group HML não consta a máquina vitual.

    <img src="./img/07.png" width="700">

* O Resource Group PRD consta com a máquina virtual.

    <img src="./img/08.png" width="700">


# 3. 💻 Comandos / Scripts Utilizados

> Registrar somente os comandos relevantes para reprodução do procedimento.

```powershell
    
    Nenhum comando foi aplicado.

```
# 4. 🔎 Validação dos usuários

* A máquina virtual que estava no Resource Group **rg-ti-dev-hml** foi movida para resource group **rg-ti-dev-prd** .

    <img src="./img/09.png" width="700">

# 5. 📸 Evidências

```
📁 TASK-2026-0211-001
└── 📁 img
    ├── 📄 [01.png](./img/01.png)
    ├── 📄 [02.png](./img/02.png)
    ├── 📄 [03.png](./img/03.png)
    ├── 📄 [04.png](./img/04.png)
    ├── 📄 [05.png](./img/05.png)
    ├── 📄 [06.png](./img/06.png)
    └── 📄 [07.png](./img/07.png)
```
    
# 6.🏁 Encerramento

* **Motivo do encerramento:** 

    * Solicitação atendida e validada com sucesso.

    * Não foi gerada nenhuma instabilidade durante o processo de mover a VM entre RG.

* **Próxima ação:** Nenhuma ação pendente.

* Status:

    ```
    ☐ Em análise
    ☐ Em implementação
    ☐ Aguardando validação
    ☑ Concluído
    ```

* Analista responsável: Fabio Silva

#