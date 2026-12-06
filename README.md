[![arckhe-lk_agente_v3 — ARCKHÉ AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-lk_agente_v3/guia/)

# 🎙️ LiveKit Agent V3 - Versão Isolada

**Versão:** 3.0
**Data:** Outubro 2025
**Status:** Estável e Funcional

---

## 📋 Sobre

Agente de voz simples em português brasileiro para LiveKit.

### ✨ Características:
- ✅ **STT:** Deepgram Nova-2 (português brasileiro)
- ✅ **LLM:** OpenAI GPT-4o-mini
- ✅ **TTS:** OpenAI TTS (voz "alloy")
- ✅ **Idioma:** Português brasileiro natural

### 🛠️ Ferramentas Disponíveis:

1. **`get_current_time()`** - Consulta hora e data
   - Exemplo: _"Que horas são?"_
   - Exemplo: _"Que dia é hoje?"_

2. **`get_weather(city)`** - Clima simulado
   - Exemplo: _"Como está o tempo em São Paulo?"_
   - Exemplo: _"Qual a temperatura no Rio?"_

---

## 🚀 Instalação

### 1. **Requisitos:**
- Python 3.10+
- Conta LiveKit
- API Keys: OpenAI, Deepgram

### 2. **Criar ambiente virtual:**
```bash
python -m venv venv
```

### 3. **Ativar ambiente virtual:**

**Windows:**
```bash
venv\Scripts\activate
```

**Linux/Mac:**
```bash
source venv/bin/activate
```

### 4. **Instalar dependências:**
```bash
pip install -r requirements.txt
```

### 5. **Configurar variáveis de ambiente:**

Copie `.env.example` para `.env`:
```bash
copy .env.example .env
```

Edite `.env` com suas chaves:
```ini
LIVEKIT_URL=ws://localhost:7880
LIVEKIT_API_KEY=sua_key
LIVEKIT_API_SECRET=sua_secret
OPENAI_API_KEY=sk-...
DEEPGRAM_API_KEY=...
```

---

## 🎬 Como Usar

### **Opção 1: Script de inicialização (Windows)**
```bash
start.bat
```

### **Opção 2: Comando direto**
```bash
python agent.py dev
```

### **Opção 3: Em produção**
```bash
python agent.py start
```

---

## 💬 Exemplos de Uso

Após iniciar o agente, conecte-se via LiveKit client e teste:

### Consultar Hora:
```
👤 "Que horas são?"
🤖 "Agora são 14:35. Hoje é sexta-feira, 12 de outubro de 2025."

👤 "Que horas são em Nova York?"
🤖 "Em Nova York, agora são 07:35. Hoje é sexta-feira, 12 de outubro de 2025."
```

### Consultar Clima:
```
👤 "Como está o tempo em São Paulo?"
🤖 "☀️ Previsão para São Paulo:
     • Condição: ensolarado
     • Temperatura: 28°C (sensação de 30°C)
     • Umidade: 65%
     • Vento: 15 km/h"

👤 "Qual a temperatura no Rio?"
🤖 "🌧️ Previsão para Rio de Janeiro:
     • Condição: chuvoso
     • Temperatura: 22°C (sensação de 20°C)
     • Umidade: 85%
     • Vento: 20 km/h"
```

### Conversação Geral:
```
👤 "Oi, tudo bem?"
🤖 "Olá! Tudo ótimo, obrigado! Como posso te ajudar hoje?"

👤 "Me conte uma piada"
🤖 "Por que o livro de matemática se suicidou? Porque tinha muitos problemas!"
```

---

## 📁 Estrutura de Arquivos

```
lk_agente_v3/
├── agent.py            # Código principal do agente
├── requirements.txt    # Dependências Python
├── .env.example       # Template de configuração
├── .env               # Configuração (não versionado)
├── start.bat          # Script de inicialização (Windows)
├── README.md          # Esta documentação
└── venv/              # Ambiente virtual (criado após instalação)
```

---

## 🔧 Configuração Avançada

### Mudar Voz do TTS:

Edite `agent.py` na linha 127:
```python
tts=openai.TTS(
    voice="alloy"  # Opções: alloy, echo, fable, onyx, nova, shimmer
)
```

**Vozes disponíveis:**
- `alloy` - Voz neutra (padrão)
- `echo` - Voz masculina
- `fable` - Voz britânica
- `onyx` - Voz profunda
- `nova` - Voz feminina
- `shimmer` - Voz suave

### Mudar Modelo LLM:

Edite `agent.py` na linha 124:
```python
llm=openai.LLM(model="gpt-4o-mini")  # Pode usar: gpt-4, gpt-3.5-turbo, etc
```

### Desabilitar Logging:

Edite `agent.py` na linha 24:
```python
logging.basicConfig(level=logging.WARNING)  # Menos verboso
```

---

## 🐛 Troubleshooting

### Problema: "ModuleNotFoundError: No module named 'livekit'"

**Solução:**
```bash
# Certifique-se de estar no ambiente virtual
venv\Scripts\activate

# Reinstale as dependências
pip install -r requirements.txt
```

### Problema: "Invalid API key"

**Solução:**
- Verifique se `.env` existe e está configurado corretamente
- Confirme que as chaves API estão válidas
- Certifique-se de não ter espaços extras no `.env`

### Problema: Agente não responde em português

**Solução:**
- Verifique se o STT está configurado como `pt-BR` (linha 118-120)
- Confirme que as instruções do agente estão em português (linha 33-45)

### Problema: "Connection refused"

**Solução:**
- Certifique-se de que o LiveKit server está rodando
- Verifique o `LIVEKIT_URL` no `.env`
- Se local, use: `ws://localhost:7880`

---

## 📊 Especificações Técnicas

### Performance:
- **Latência média:** ~500-800ms
- **Uso de memória:** ~200-300MB
- **CPU:** Baixo (maior uso no STT/TTS)

### Limites:
- **Histórico de conversação:** Gerenciado pelo LiveKit
- **Duração máxima de áudio:** Sem limite (streaming)
- **Conexões simultâneas:** Depende do plano LiveKit

### Modelos Usados:
- **STT:** Deepgram Nova-2 (pt-BR)
- **LLM:** OpenAI GPT-4o-mini
- **TTS:** OpenAI TTS

---

## 🔒 Segurança

### Boas Práticas:

1. **NUNCA** commite `.env` para git
2. **SEMPRE** use `.env.example` como template
3. **ROTACIONE** suas API keys regularmente
4. **MONITORE** uso de API para evitar custos inesperados

### Arquivo `.gitignore`:
```
.env
venv/
__pycache__/
*.pyc
*.log
```

---

## 📈 Diferenças entre Versões

### V3 vs V4:
| Recurso | V3 | V4 |
|---------|----|----|
| STT Português | ✅ | ✅ |
| TTS OpenAI | ✅ | ✅ |
| Hora/Data | ✅ | ✅ |
| Clima | ✅ Simulado | ✅ Simulado |
| Google Calendar | ❌ | ✅ |
| Busca Web | ❌ | ✅ |
| Tarefas | ❌ | ✅ |
| Email | ❌ | ✅ Simulado |
| Router Cognitivo | ❌ | ✅ |
| Contexto | ❌ | ✅ |

**V3 é ideal se você quer:**
- ✅ Solução simples e rápida
- ✅ Menos dependências
- ✅ Fácil de entender e modificar
- ✅ Apenas conversação + hora/clima

**V4 é ideal se você precisa:**
- ✅ Integração com Google Calendar
- ✅ Busca web em tempo real
- ✅ Gerenciamento de tarefas
- ✅ Arquitetura modular avançada

---

## 🆘 Suporte

### Documentação Oficial:
- [LiveKit Docs](https://docs.livekit.io/)
- [LiveKit Agents](https://docs.livekit.io/agents/)
- [OpenAI API](https://platform.openai.com/docs/)
- [Deepgram API](https://developers.deepgram.com/)

### Issues Comuns:
- [LiveKit Community](https://github.com/livekit/livekit/discussions)
- [OpenAI Community](https://community.openai.com/)

---

## 📝 Changelog

### V3.0 (Outubro 2025)
- ✅ Versão isolada criada
- ✅ STT em português (Deepgram)
- ✅ TTS OpenAI com voz natural
- ✅ Ferramentas: hora/data, clima
- ✅ Instruções otimizadas em português
- ✅ Documentação completa

---

## 📜 Licença

Este é um projeto educacional. Use por sua conta e risco.

**Custos de API:**
- OpenAI: ~$0.002 por minuto de conversação
- Deepgram: ~$0.0043 por minuto de áudio
- LiveKit: Plano gratuito disponível

---

## 🎯 Próximos Passos

Depois de testar o V3, você pode:

1. **Adicionar ferramentas customizadas** no `agent.py`
2. **Integrar APIs reais** (clima, notícias, etc.)
3. **Personalizar instruções** para seu caso de uso
4. **Migrar para V4** se precisar de recursos avançados

---

**🎉 Divirta-se com seu agente de voz em português!**

Para dúvidas ou sugestões, consulte a documentação do LiveKit.
