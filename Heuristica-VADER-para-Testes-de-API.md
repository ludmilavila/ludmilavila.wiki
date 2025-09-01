# 🔍 Heurística VADER para Testes de API

Se você trabalha com **qualidade de software**, especialmente com APIs, essa sigla pode ser uma grande aliada no seu dia a dia!

Recentemente, tive contato com esse conceito durante a mentoria com o **Júlio de Lima**, e achei tão útil que decidi compartilhar aqui para quem ainda não conhece.

A ideia é simples, mas valiosa: a heurística **VADER** é como um **checklist estruturado** que nos guia sobre o que testar, o que observar ou onde buscar falhas em uma API.

Cada letra representa um ponto a ser verificado nos testes de API:

---

## ✅ V – Verbos (Métodos HTTP)

Verifique se a API aceita apenas os métodos esperados em cada endpoint.  
Exemplo: um endpoint de login deve aceitar apenas **POST**.  
Se alguém tentar usar **GET, PUT ou DELETE**, a API deve retornar **405 Method Not Allowed**.

---

## ✅ A – Autenticação e Autorização

Verifique respostas como **401 (Unauthorized)** e **403 (Forbidden)**.  
- **401:** token não enviado, inválido ou expirado  
- **403:** token válido, mas usuário sem permissão para acessar o recurso

---

## ✅ D – Dados

Verifique se os dados retornados pela API estão de acordo com o **schema** ou documentação.  
Se houver divergência entre a resposta e o schema, isso deve ser reportado para que a documentação ou o código seja corrigido.

---

## ✅ E – Erros

Verifique se códigos como **400, 404, 405 e 500** estão sendo retornados com **mensagens claras e coerentes** com o erro.

---

## ✅ R – Responsividade

Avalie se o **tempo de resposta** está aceitável e como a API se comporta sob carga ou em situações de lentidão.

---

📌 Essa abordagem tem me ajudado a estruturar melhor os testes e garantir mais qualidade nas entregas.

---

🧠 Para compartilhar esse conteúdo de forma mais **visual e didática**, criei um **mind map** representando a heurística VADER.  
A imagem está abaixo:  

![Mind Map VADER](./https://github.com/user-attachments/assets/d8065436-4f1b-4cd5-956c-8544721b33f0)
