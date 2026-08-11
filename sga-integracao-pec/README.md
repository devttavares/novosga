# SGA - Sistema de Gerenciamento de Fila para e-SUS PEC

## 🏥 Visão Geral

Sistema de chamada de pacientes integrado ao e-SUS PEC, com painel TV personalizável para cada unidade de saúde.

## ✨ Funcionalidades

### 🔗 Integração e-SUS PEC
- Conexão via API com o e-SUS PEC
- Busca automática de pacientes da fila de espera
- Sem necessidade de cadastro manual
- Respeita prioridades (Normal, Prioritário, Emergência)

### 📢 Chamada de Pacientes
- Botão "Chamar Paciente" diretamente no PEC
- Lista de pacientes ordenada por prioridade e hora de chegada
- Definição de consultório/sala no momento da chamada
- Anúncio por voz automático (Web Speech API)

### 📺 Painel TV
- Display em tempo real com:
  - Senha atual
  - Nome completo do paciente
  - Consultório/Sala designado
- Próximos 3 pacientes na fila
- Relógio em tempo real
- **Totalmente personalizável**:
  - Nome da unidade
  - Cores do painel
  - Layout editável

### 🏢 Múltiplas Unidades
- Cadastro de várias unidades de saúde
- Cada unidade com seu próprio painel TV
- Configurações independentes por unidade
- Seleção rápida entre unidades

## 🚀 Como Usar

### 1. Abrir o Sistema
```bash
# Abra o arquivo index.html em qualquer navegador moderno
# Ou use um servidor local:
python3 -m http.server 8000
# Acesse: http://localhost:8000
```

### 2. Configurar Integração
1. Vá na aba **⚙️ Configuração**
2. Insira a URL da API do e-SUS PEC
3. Insira o token de acesso
4. Informe o CNS do profissional
5. Clique em **🔌 Testar Conexão**

### 3. Selecionar Unidade
1. Escolha a unidade no dropdown
2. Ou cadastre novas unidades na aba **🏢 Unidades**

### 4. Chamar Pacientes
1. Vá na aba **📢 Chamar Paciente**
2. Clique em **🔄 Atualizar Lista** para buscar do PEC
3. Clique em **📢 Chamar** no paciente desejado
4. Informe o consultório/sala
5. O sistema anuncia por voz e atualiza o painel TV

### 5. Exibir Painel TV
1. Vá na aba **📺 Painel TV**
2. Personalize as configurações visuais
3. Clique em **🖥️ Abrir em Tela Cheia**
4. Conecte uma TV/monitor para exibição pública

## 🔧 Integração com e-SUS PEC

### Endpoint da API
```javascript
// Buscar pacientes na fila
GET /api/fila/{unidadeId}

// Resposta esperada
{
  "pacientes": [
    {
      "id": "123",
      "nome": "Nome do Paciente",
      "cns": "123456789012345",
      "prioridade": "normal|priority|emergency",
      "dataChegada": "2024-01-15T08:30:00"
    }
  ]
}
```

### Código de Integração
No arquivo `index.html`, substitua a função `loadPatients()`:

```javascript
async function loadPatients() {
    const unidadeId = document.getElementById('unidadeSelect').value;
    const pecUrl = document.getElementById('pecUrl').value;
    const token = document.getElementById('pecToken').value;

    try {
        const response = await fetch(`${pecUrl}/fila/${unidadeId}`, {
            headers: {
                'Authorization': `Bearer ${token}`,
                'Content-Type': 'application/json'
            }
        });
        
        const data = await response.json();
        pacientesFila = data.pacientes;
        renderPatients();
    } catch (error) {
        console.error('Erro ao buscar pacientes:', error);
        alert('Erro ao conectar com e-SUS PEC');
    }
}
```

## 🎨 Personalização do Painel TV

### Cores e Temas
Edite no editor visual ou diretamente no código:

```javascript
let configuracaoTV = {
    unidadeNome: 'UBS Centro',
    corFundo: '#1a1a2e'
};
```

### Layout Personalizado
Modifique o CSS na função `openTVDashboard()` para criar layouts únicos.

## 💾 Armazenamento de Dados

O sistema usa LocalStorage para:
- Lista de unidades cadastradas
- Configurações do painel TV
- Preferências do usuário

Dados persistem mesmo após fechar o navegador.

## 🔊 Anúncio por Voz

O sistema usa a Web Speech API para anunciar:
```
"Atenção: [Nome do Paciente], dirigir-se ao [Consultório]"
```

Funciona em navegadores modernos:
- ✅ Google Chrome
- ✅ Microsoft Edge
- ✅ Safari
- ⚠️ Firefox (pode exigir configuração)

## 📱 Responsividade

O sistema é totalmente responsivo e funciona em:
- Desktops
- Tablets
- Smartphones
- Smart TVs

## 🔐 Segurança

- Token de acesso armazenado apenas na sessão
- Comunicação HTTPS recomendada
- CNS do profissional para auditoria
- Logs de chamadas para rastreabilidade

## 🛠️ Tecnologias Utilizadas

- **HTML5** - Estrutura semântica
- **CSS3** - Estilização e animações
- **JavaScript ES6+** - Lógica do sistema
- **Web Speech API** - Anúncios por voz
- **LocalStorage** - Persistência de dados
- **Fetch API** - Comunicação com e-SUS PEC

## 📋 Requisitos

- Navegador moderno (Chrome 80+, Firefox 75+, Safari 13+)
- Conexão com e-SUS PEC (para integração real)
- Alto-falantes para anúncios por voz
- TV/Monitor para painel de senhas

## 🔄 Atualizações em Tempo Real

Para produção, implemente WebSocket ou polling:

```javascript
// Polling a cada 10 segundos
setInterval(() => {
    loadPatients();
    updateTVDisplay();
}, 10000);

// Ou WebSocket
const ws = new WebSocket('wss://esus.saude.gov.br/ws/fila');
ws.onmessage = (event) => {
    const dados = JSON.parse(event.data);
    pacientesFila = dados.pacientes;
    renderPatients();
    updateTVDisplay();
};
```

## 📞 Suporte

Para dúvidas ou problemas na integração com e-SUS PEC, consulte:
- Documentação oficial do e-SUS PEC
- Suporte técnico do Ministério da Saúde
- Comunidade de desenvolvedores SUS

---

**Desenvolvido para o Sistema Único de Saúde - SUS** 🇧🇷
