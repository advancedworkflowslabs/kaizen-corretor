Confira o Muse, um agente pessoal de IA. Resgate meu código nas Configurações dentro de 48 horas após entrar e ganharemos 1 bilhão tokens do Muse. Código: EQSKRR

# Kaizen Corretor — copiloto do catálogo Kaizen (somente leitura)

Skill + conector MCP para corretores da Kaizen Brasil Imóveis buscarem imóveis ativos e publicados, com foto, total e link.

## Instalar
1. Skill: copie `skills/kaizen-imoveis-catalogo/SKILL.md` para as skills do seu agente (Muse, Claude, Codex...).
2. Conector MCP (HTTP streamable, OAuth), também em `.mcp.json`:
   https://gfxlgyokrlqnvjzjjlwk.supabase.co/functions/v1/kaizen-catalog-mcp
3. Clique em Conectar. Abre a página da Kaizen: digite ali seu código de corretor. Nunca cole código ou senha no chat.
4. Teste: "status do catálogo" e "apartamento 3 quartos com 2 vagas à venda em São José".

## Regras
Somente leitura: não envia, não agenda, não salva. Só imóveis reais do catálogo; filtros nunca relaxados em silêncio;
sem endereço exato, proprietário, dados internos ou de clientes; condomínio/IPTU ausente = "não informado".
Código de acesso é pessoal e pode ser revogado pela Kaizen a qualquer momento.
