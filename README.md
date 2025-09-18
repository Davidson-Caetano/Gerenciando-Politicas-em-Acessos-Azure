📘 Gerenciando Políticas de Acesso no Azure
Este modelo foi extremamente útil para demonstrar como seguir boas práticas dentro do ambiente Azure pode gerar economia para a empresa e destacar o profissional como alguém que domina os processos da plataforma.
🔑 Temas abordados:
- Azure Policy e suas classificações
- Bloqueio de recursos
- Portal de Confiança
- Azure Purview

🛡️ Azure Policy
Ferramenta poderosa para impor regras e padrões dentro do ambiente Azure. As políticas são aplicadas acima da assinatura, garantindo que todos os recursos estejam em conformidade com as diretrizes da empresa.
Principais conceitos:
- Non-Compliant: Serviços que não seguem as regras definidas. Exemplo: se você cria uma política que exige que todas as VMs estejam na região Brasil, mas já existem VMs na Austrália, essas serão marcadas como non-compliant.
- Remediação: Permite aplicar correções automáticas para alinhar os recursos às políticas. Deve ser usada com cautela, pois alterações podem impactar operações. Exemplo: alterar o caminho de uma pasta compartilhada pode causar perda de acesso para diversos usuários.
- Compliant: Indica que os recursos estão em conformidade com as políticas definidas.

🔒 Bloqueio de Recursos
Ferramenta útil para manter a integridade de ambientes organizacionais. Dois tipos principais:
ReadOnly Permite apenas leitura dos recursos. Ideal para projetos finalizados.
Excluir Permite edição e movimentação, mas impede exclusão. Protege contra erros.


🔍 Azure Purview
Serviço essencial para administração de dados no Azure, focado em governança, risco e conformidade.
Exemplo prático:
Imagine uma planilha com dados sensíveis de clientes. Com o Purview, é possível rastrear:
- Quem acessou
- Quando e de onde
- Quais alterações foram feitas
- Onde o arquivo foi salvo
🔁 Isso garante rastreabilidade completa e fortalece a segurança da informação
