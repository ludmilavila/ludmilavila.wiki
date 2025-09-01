# 🔍 Filtrando Campos Específicos em JSON no Postman

🔍 Você já perdeu tempo procurando campos específicos em uma resposta JSON enorme no Postman?

Isso estava me atrapalhando nos testes: a resposta JSON tinha dezenas de campos, mas eu só precisava validar alguns deles.  
Ficar usando a lupa ou rolando o corpo da resposta estava me fazendo perder tempo e foco.

💡 A solução?  
Um pequeno script na aba "Scripts" do Postman que filtra e imprime no console apenas os campos que eu preciso validar.

✨ Resultado:  
Ao executar a requisição, o console do Postman me mostra apenas os dados que realmente importam para o teste, sem precisar vasculhar o JSON inteiro.

📌 Isso agiliza meus testes, reduz erros e facilita muito quando preciso validar várias combinações rapidamente.

Veja no print abaixo um exemplo fictício com dados comuns de cadastro de cliente que preparei para ilustrar o script.
![Exemplo de Script Postman](https://github.com/user-attachments/assets/24bc8849-1d31-42ab-bac4-b40d273b1afb)