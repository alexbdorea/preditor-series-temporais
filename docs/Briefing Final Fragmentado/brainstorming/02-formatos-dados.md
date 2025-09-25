# Sessão de Brainstorming - Branch 2: Formatos de Entrada de Dados

**Agente:** Mary - Analista de Negócios  
**Metodologia:** BMAD Brainstorming Method  
**Data:** 18 de Setembro de 2024

## CSV (Comma-Separated Values)

### Descrição
Formato universal para dados tabulares, amplamente utilizado em análise de dados.

### Estrutura
- Linhas como registros
- Colunas como variáveis
- Separadores específicos (vírgula, ponto-e-vírgula, tab)
- Encoding configurável

### Vantagens
- Universal e amplamente suportado
- Legível por humanos
- Compacto em termos de armazenamento
- Suporte nativo em pandas e outras bibliotecas

### Desvantagens
- Sem metadados estruturados
- Tipagem fraca de dados
- Problemas com encoding e caracteres especiais
- Limitado para dados hierárquicos

### Casos de Uso
- Dados estruturados simples
- Exportação de sistemas legados
- Intercâmbio entre sistemas
- Dados de pesquisa acadêmica

## Excel (XLS, XLSX)

### Descrição
Formato de planilha Microsoft Excel, amplamente utilizado em ambientes corporativos.

### Estrutura
- Múltiplas planilhas
- Fórmulas e cálculos
- Formatação condicional
- Células com diferentes tipos de dados

### Vantagens
- Interface familiar para usuários
- Suporte a múltiplas planilhas
- Metadados ricos
- Formatação avançada

### Desvantagens
- Formato proprietário
- Tamanho de arquivo grande
- Complexidade de parsing
- Versões diferentes com compatibilidade limitada

### Casos de Uso
- Dados de negócios
- Relatórios financeiros
- Análise interativa
- Planilhas de controle

## JSON (JavaScript Object Notation)

### Descrição
Formato de intercâmbio de dados baseado em texto, amplamente utilizado em web APIs.

### Estrutura
- Objetos aninhados
- Arrays e listas
- Tipos de dados ricos
- Sintaxe clara e estruturada

### Vantagens
- Flexibilidade estrutural
- Suporte a tipos complexos
- Padrão web moderno
- Fácil parsing programático

### Desvantagens
- Verbose comparado a outros formatos
- Menos eficiente para dados numéricos
- Parsing complexo para estruturas profundas
- Maior tamanho de arquivo

### Casos de Uso
- Dados hierárquicos
- APIs web
- Configuração de sistemas
- Dados de aplicativos web

## Parquet

### Descrição
Formato de coluna otimizado para analytics, amplamente utilizado em big data.

### Estrutura
- Armazenamento colunar
- Compressão eficiente
- Metadados integrados
- Suporte a tipos complexos

### Vantagens
- Eficiência em leitura e consulta
- Excelente compressão
- Performance superior em analytics
- Suporte a tipos complexos

### Desvantagens
- Menos legível por humanos
- Requer bibliotecas específicas
- Não é ideal para escrita frequente
- Complexidade de implementação

### Casos de Uso
- Big data e data lakes
- Analytics em larga escala
- Data warehousing
- Processamento distribuído

## Banco de Dados (PostgreSQL, SQL Server, MySQL, Oracle)

### Descrição
Conexão direta com bancos de dados relacionais para acesso a dados em tempo real.

### Estrutura
- Tabelas relacionais
- Consultas SQL
- Transações ACID
- Integridade referencial

### Vantagens
- Dados em tempo real
- Segurança e controle de acesso
- Integridade referencial
- Escalabilidade horizontal

### Desvantagens
- Complexidade de configuração
- Gerenciamento de conexões
- Requer conhecimento de SQL
- Preocupações com segurança

### Casos de Uso
- Dados transacionais
- Sistemas empresariais
- Dados em tempo real
- Aplicações multiusuário

## Outros Formatos Considerados

### XML
- Estrutura hierárquica rica
- Suporte a metadados
- Verbose e complexo
- Menos eficiente que JSON

### HDF5
- Formato científico
- Suporte a arrays multidimensionais
- Eficiente para dados numéricos
- Complexo de implementar

### Avro
- Schema evolution
- Compacto e eficiente
- Integração com ecossistema Hadoop
- Menos utilizado fora de big data

### Feather
- Formato rápido de leitura/escrita
- Ideal para dados temporários
- Limitado para armazenamento permanente
- Integração com Python/R

---

*Documento: Sessão de Brainstorming - Branch 2*  
*Parte do Briefing Fragmentado - Projeto Preditor de Séries Temporais*