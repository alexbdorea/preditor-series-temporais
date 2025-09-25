# Sessão de Brainstorming - Branch 4: Visualização Plotly com Storytelling

**Agente:** Mary - Analista de Negócios  
**Metodologia:** BMAD Brainstorming Method  
**Data:** 18 de Setembro de 2024

## Princípios de Storytelling

### Narrativa Clara
- **Começo definido:** Contexto e objetivo da análise
- **Meio estruturado:** Progressão lógica de descobertas
- **Fim conclusivo:** Insights e recomendações
- **Arco narrativo:** Mantém o interesse do usuário

### Foco na Audiência
- **Adaptação ao nível técnico** do usuário
- **Linguagem apropriada** para o contexto
- **Profundidade adequada** ao conhecimento
- **Exemplos relevantes** para o domínio

### Progressão Lógica
- **Da visão geral para detalhes específicos**
- **Do passado para o futuro** (previsões)
- **Do simples para o complexo**
- **Do problema para a solução**

### Contexto Relevante
- **Informações de fundo** importantes
- **Interpretação clara** dos resultados
- **Limitações conhecidas** dos modelos
- **Recomendações acionáveis**

## Tipos de Visualizações

### Série Temporal Principal
```python
fig = go.Figure()
fig.add_trace(go.Scatter(
    x=data.index,
    y=data['valor'],
    name='Dados Reais',
    line=dict(color='blue', width=2)
))
fig.update_layout(
    title='Série Temporal - Evolução Histórica',
    xaxis_title='Período',
    yaxis_title='Valor',
    template='plotly_white'
)
```

### Previsão vs Real
```python
fig.add_trace(go.Scatter(
    x=previsao.index,
    y=previsao['predito'],
    name='Previsão',
    line=dict(color='red', width=2, dash='dash')
))

# Intervalo de confiança
fig.add_trace(go.Scatter(
    x=previsao.index,
    y=previsao['upper_ci'],
    fill=None,
    mode='lines',
    line_color='rgba(255,0,0,0.1)',
    showlegend=False
))
```

### Decomposição de Séries
```python
from plotly.subplots import make_subplots

fig = make_subplots(
    rows=4, cols=1,
    subplot_titles=('Original', 'Tendência', 'Sazonalidade', 'Residual'),
    vertical_spacing=0.08
)

fig.add_trace(go.Scatter(x=data.index, y=data['valor'], name='Original'), row=1, col=1)
fig.add_trace(go.Scatter(x=data.index, y=tendencia, name='Tendência'), row=2, col=1)
fig.add_trace(go.Scatter(x=data.index, y=sazonalidade, name='Sazonalidade'), row=3, col=1)
fig.add_trace(go.Scatter(x=data.index, y=residual, name='Residual'), row=4, col=1)
```

### Comparação de Modelos
```python
fig = make_subplots(
    rows=2, cols=2,
    subplot_titles=('MAE', 'RMSE', 'R²', 'Tempo de Execução'),
    specs=[[{'type': 'bar'}, {'type': 'bar'}],
           [{'type': 'bar'}, {'type': 'bar'}]]
)

# Adicionar traces para cada métrica
fig.add_trace(go.Bar(x=modelos, y=mae_values, name='MAE'), row=1, col=1)
fig.add_trace(go.Bar(x=modelos, y=rmse_values, name='RMSE'), row=1, col=2)
fig.add_trace(go.Bar(x=modelos, y=r2_values, name='R²'), row=2, col=1)
fig.add_trace(go.Bar(x=modelos, y=tempo_values, name='Tempo (s)'), row=2, col=2)
```

### Análise de Resíduos
```python
fig = make_subplots(
    rows=2, cols=2,
    subplot_titles=('Resíduos vs Tempo', 'Histograma', 'Q-Q Plot', 'ACF'),
    specs=[[{'type': 'scatter'}, {'type': 'histogram'}],
           [{'type': 'scatter'}, {'type': 'scatter'}]]
)
```

## Elementos Interativos

### Zoom e Pan
- **Navegação detalhada** em áreas de interesse
- **Seleção de períodos específicos**
- **Zoom automático** em anomalias
- **Pan suave** para séries longas

### Hover e Tooltips
```python
fig.update_traces(
    hovertemplate="<b>%{x}</b><br>" +
                  "Valor: %{y:.2f}<br>" +
                  "Modelo: %{text}<br>" +
                  "<extra></extra>"
)
```

### Seleção e Filtragem
```python
# Dropdown para seleção
dropdown_buttons = [
    dict(label="Todos os Dados",
         method="relayout",
         args=[{"xaxis.range": [None, None]}]),
    dict(label="Último Ano",
         method="relayout",
         args=[{"xaxis.range": [data.index[-12], data.index[-1]]}]),
    dict(label="Último Mês",
         method="relayout",
         args=[{"xaxis.range": [data.index[-1], data.index[-1]]}])
]

fig.update_layout(
    updatemenus=[dict(type="dropdown", buttons=dropdown_buttons)]
)
```

### Animação e Transições
```python
frames = []
for i in range(len(previsao)):
    frame = go.Frame(
        data=[go.Scatter(
            x=previsao.index[:i+1],
            y=previsao['predito'][:i+1],
            name='Previsão Progressiva'
        )],
        name=f'frame_{i}'
    )
    frames.append(frame)

fig.frames = frames
```

### Exportação de Visualizações
```python
fig.update_layout(
    updatemenus=[dict(
        type="buttons",
        direction="left",
        buttons=list([
            dict(args=[{"visible": True}], label="Todos", method="restyle"),
            dict(args=[{"visible": [True, False]}], label="Dados", method="restyle"),
            dict(args=[{"visible": [False, True]}], label="Previsão", method="restyle")
        ]),
        pad={"r": 10, "t": 10},
        showactive=True,
        x=0.011,
        xanchor="right",
        y=1.02,
        yanchor="top"
    )]
)
```

## Best Practices

### Cores Consistentes
```python
# Paleta de cores consistente
cores = {
    'dados_reais': '#1f77b4',
    'previsao': '#ff7f0e',
    'intervalo_confianca': 'rgba(255, 127, 14, 0.2)',
    'anomalias': '#d62728',
    'tendencia': '#2ca02c',
    'sazonalidade': '#9467bd'
}
```

### Tipografia Clara
```python
fig.update_layout(
    font=dict(
        family="Arial, sans-serif",
        size=12,
        color="#333333"
    ),
    title_font=dict(size=16, color="#222222"),
    xaxis_title_font=dict(size=14),
    yaxis_title_font=dict(size=14)
)
```

### Espaçamento Adequado
```python
fig.update_layout(
    margin=dict(l=50, r=50, t=50, b=50),
    autosize=True,
    height=600
)
```

### Acessibilidade
```python
fig.update_layout(
    colorway=["#1f77b4", "#ff7f0e", "#2ca02c", "#d62728", "#9467bd"],
    plot_bgcolor='white',
    paper_bgcolor='white',
    font_color='#333333'
)
```

## Template de Visualização

### Template Personalizado
```python
template_custom = {
    'layout': {
        'template': 'plotly_white',
        'xaxis': {'showgrid': False, 'zeroline': False},
        'yaxis': {'showgrid': True, 'gridcolor': '#f0f0f0'},
        'plot_bgcolor': 'white',
        'paper_bgcolor': 'white',
        'font': {'color': '#333333'},
        'title': {'x': 0.5, 'xanchor': 'center'}
    }
}
```

### Funções Utilitárias
```python
def criar_grafico_previsao(dados, previsao, titulo="Previsão de Séries Temporais"):
    fig = go.Figure()
    
    # Dados reais
    fig.add_trace(go.Scatter(
        x=dados.index, y=dados['valor'],
        name='Dados Reais',
        line=dict(color='#1f77b4', width=2)
    ))
    
    # Previsão
    fig.add_trace(go.Scatter(
        x=previsao.index, y=previsao['predito'],
        name='Previsão',
        line=dict(color='#ff7f0e', width=2, dash='dash')
    ))
    
    # Layout
    fig.update_layout(
        title=titulo,
        template='plotly_white',
        hovermode='x unified'
    )
    
    return fig
```

---

*Documento: Sessão de Brainstorming - Branch 4*  
*Parte do Briefing Fragmentado - Projeto Preditor de Séries Temporais*