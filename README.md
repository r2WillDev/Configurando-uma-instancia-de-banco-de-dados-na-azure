

## Pré-requisitos
Antes de começar, certifique-se de possuir:
- Uma **conta ativa no Azure** com uma assinatura válida.
- Acesso ao **Portal do Azure** (https://portal.azure.com).
- (Opcional) **Azure CLI** ou **PowerShell** instalados, caso prefira executar automações em vez de usar o portal.
- Uma ferramenta cliente como o **SQL Server Management Studio (SSMS)** para conectar-se à instância após a criação.

---

## Guia Passo a Passo

### 1. Criar um Grupo de Recursos
Um **Grupo de Recursos** é um contêiner lógico dentro do Azure que permite organizar e gerenciar recursos relacionados a um mesmo projeto ou solução.  
Criar um grupo exclusivo para este laboratório é uma prática recomendada, pois facilita o gerenciamento e a exclusão de todos os recursos de uma só vez, caso você não precise mais deles.

**Instruções:**
1. No [Portal do Azure](https://portal.azure.com), no menu lateral, clique em **Grupos de recursos**.
2. Clique em **Criar**.
3. Informe:
   - **Nome do Grupo de Recursos:**  
     Exemplo:  
     ```sql-mi-grupo-recursos```
   - **Região:** selecione a região mais próxima de seus usuários ou cargas de trabalho para reduzir a latência.
4. Clique em **Revisar + Criar** e depois em **Criar**.

---

### 2. Configurar a Rede Virtual (VNet) e Sub-rede Dedicada
A **Rede Virtual (VNet)** é essencial para garantir conectividade e isolamento de rede para os recursos do Azure. A Instância Gerenciada de SQL precisa estar em uma rede bem definida, pois o serviço injeta automaticamente componentes de rede internos na sub-rede dedicada.

O **espaço de endereçamento (CIDR)** define a faixa de endereços IP que poderá ser utilizada pela rede. Por exemplo, `10.0.0.0/16` fornece uma ampla gama de endereços, enquanto sub-redes menores, como `10.0.0.0/24`, dividem esse espaço em blocos utilizáveis para diferentes recursos.

**Instruções:**
1. No portal, pesquise por **Rede Virtual** e clique em **Criar**.
2. Defina:
   - **Nome da VNet:**  
     ```sql-mi-vnet```
   - **Espaço de Endereçamento (CIDR):** Exemplo: `10.0.0.0/16`
   - **Nome da Sub-rede:**  
     ```sql-mi-subnet```
   - **Intervalo da Sub-rede:** Exemplo: `10.0.0.0/24`
3. Finalize clicando em **Revisar + Criar** e depois em **Criar**.
>[!WARNING]
   >A Instância Gerenciada de SQL exige uma **sub-rede dedicada**. Isso ocorre porque o Azure precisa injetar recursos auxiliares de rede nessa sub-rede. Se ela for compartilhada com outros recursos, o provisionamento falhará.

---

### 3. Criar a Instância Gerenciada de SQL
Agora que você possui a infraestrutura básica (grupo de recursos e rede), é hora de provisionar a instância. Este é o recurso central do guia.

**Instruções:**
1. No portal, pesquise por **Instância Gerenciada de SQL** e clique em **Criar**.
2. Em **Noções Básicas**, configure:
   - **Assinatura** e **Grupo de Recursos:** selecione aqueles já criados.
   - **Nome da Instância:**  
     ```sqlmi-primeira-instancia```
   - **Região:** a mesma da VNet configurada anteriormente.
   - **Nível de Serviço:** escolha entre:
     - **General Purpose**: custo mais baixo, indicado para cargas de trabalho comuns e ambientes de desenvolvimento/teste[^1].
     - **Business Critical**: oferece latência menor e alta resiliência, indicado para cargas críticas que exigem desempenho superior.
   - **Tamanho de Computação e Armazenamento:** aqui você ajusta o número de núcleos virtuais (vCores) e a capacidade de armazenamento. Mais vCores e armazenamento aumentam o desempenho, mas também os custos.
   - **Login de Administrador SQL:** defina usuário e senha fortes. Guarde essas credenciais em um local seguro (por exemplo, **Azure Key Vault** ou um gerenciador de senhas confiável).
3. Em **Rede**, selecione a **VNet** e a **sub-rede dedicada** configuradas anteriormente.
4. Clique em **Revisar + Criar** e depois em **Criar**.

> [!NOTE]
> O processo de provisionamento pode levar até **6 horas**. Esse tempo relativamente longo ocorre porque o Azure cria diversos componentes de forma integrada, incluindo rede, armazenamento e alta disponibilidade. Esse provisionamento é único: após criado, o recurso estará pronto para uso imediato.

---

### 4. Verificar o Provisionamento
Depois que a instância for criada, é importante validar que ela está ativa.

**Instruções:**
1. No portal, acesse o recurso da instância.
2. Vá até a guia **Visão Geral** e localize o **nome do host (FQDN)**. Este é o endereço que será utilizado para se conectar ao banco de dados.
3. Verifique o **status** do recurso, que deve indicar que a instância está em execução.

---

### 5. Conectar-se à Instância via SSMS
O último passo é testar a conectividade usando o **SQL Server Management Studio (SSMS)** ou outro cliente compatível.

**Instruções:**
1. Abra o **SQL Server Management Studio (SSMS)**.
2. Em **Conectar-se ao Servidor**, insira:
   - **Tipo de Servidor:** Banco de Dados do Mecanismo
   - **Nome do Servidor:** o **FQDN** obtido no portal (exemplo: `sqlmi-primeira-instancia.abcdef123.database.windows.net`).
   - **Autenticação:** Autenticação do SQL Server.
   - **Login e Senha:** definidos no momento da criação.
3. Clique em **Conectar** para validar o acesso.

> [!NOTE]
> A conectividade depende de a máquina cliente ter acesso à rede da instância. Em ambientes corporativos, pode ser necessário configurar **VPN** ou **ExpressRoute** para garantir comunicação segura entre sua rede e a VNet do Azure.

---

## Dicas e Boas Práticas

- **Gerenciamento de Custos:** Prefira a **camada General Purpose** em ambientes de teste ou desenvolvimento. Isso permite validar suas soluções gastando menos, já que os recursos mais robustos (como o nível Business Critical) podem ser reservados para produção.

- **Segurança:** Ative o **Azure Defender for SQL**, que fornece monitoramento contínuo. Ele identifica vulnerabilidades de configuração, alerta sobre atividades anômalas (como tentativas de injeção SQL) e recomenda correções para reduzir riscos de segurança.

- **Alta Disponibilidade:** Em aplicações críticas, configure **grupos de failover** e mecanismos de recuperação de desastres. Dessa forma, mesmo em caso de falhas regionais ou indisponibilidade de hardware, seus bancos de dados continuam acessíveis.

---

## Recursos Úteis
- [Documentação Oficial – Criar Instância Gerenciada de SQL](https://learn.microsoft.com/pt-br/azure/azure-sql/managed-instance/quickstart-create-sql-managed-instance)
- [Visão Geral do Azure SQL Managed Instance](https://learn.microsoft.com/pt-br/azure/azure-sql/managed-instance/sql-managed-instance-paas-overview)
- [Conectar-se à Instância com SSMS](https://learn.microsoft.com/pt-br/azure/azure-sql/managed-instance/connect-vm-instance-configure)

---

[^1]: **General Purpose** é adequado para workloads comuns e de custo controlado, equilibrando desempenho e preço. Já o **Business Critical** é voltado a cargas altamente sensíveis, com replicação síncrona e armazenamento local SSD, garantindo baixa latência e maior resiliência.
