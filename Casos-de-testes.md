
# Condições de Teste

Baseado na **ISO-29119-3**

---

## **ID 1 – Validar que o consumo é registrado ao informar alimento existente, quantidade válida e usuário autenticado**

**Prioridade:** Alta  
**Rastreabilidade:** RN3 (Não é permitido registrar consumo de alimentos inexistentes ou com quantidade insuficiente em estoque)  

**Pré-Condições:**
- Alimento existente no estoque com quantidade suficiente  
- Usuário autenticado (Dono da Casa)

---

### **Passos de Teste**

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Acessar o sistema | Tela de login apresentada |
| 2 | Fazer login como Dono da Casa | Tela de dashboard apresentada |
| 3 | Selecionar alimento existente | Dados do alimento apresentados |
| 4 | Informar quantidade menor ou igual ao disponível | N/A |
| 5 | Submeter registro de consumo | Mensagem de sucesso: **Consumo registrado** |

**Pós-Condições:**  
- Estoque do alimento é reduzido corretamente  
- Histórico de consumo atualizado  

---

## **ID 2 – Validar que não é possível registrar consumo de alimento inexistente**

**Prioridade:** Alta  
**Rastreabilidade:** RN3  

**Pré-Condições:**
- Usuário autenticado (Dono da Casa)

---

### **Passos de Teste**

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Acessar o sistema | Tela de login apresentada |
| 2 | Fazer login como Dono da Casa | Tela de dashboard apresentada |
| 3 | Tentar registrar consumo de alimento inexistente | Mensagem de erro: **"Alimento não encontrado"** |

**Pós-Condições:**  
- Nenhuma alteração no estoque ou histórico  

---

## **ID 3 – Validar que não é possível registrar consumo com quantidade maior que o estoque**

**Prioridade:** Alta  
**Rastreabilidade:** RN3  

**Pré-Condições:**
- Alimento existente no estoque  
- Usuário autenticado (Dono da Casa)

---

### **Passos de Teste**

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Acessar o sistema | Tela de login apresentada |
| 2 | Fazer login como Dono da Casa | Tela de dashboard apresentada |
| 3 | Selecionar alimento existente | Dados do alimento apresentados |
| 4 | Informar quantidade maior que o disponível | Mensagem de erro: **"Quantidade insuficiente"** |

**Pós-Condições:**  
- Nenhuma alteração no estoque ou histórico  

---

🟩 *Documento baseado na norma ISO/IEC/IEEE 29119-3 – Padrões de Teste de Software*






