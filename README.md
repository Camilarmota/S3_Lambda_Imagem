# 🖼️ AWS S3 + Lambda - Redimensionador de Imagens

Este projeto demonstra como integrar o **Amazon S3** com o **AWS Lambda** para criar um fluxo automatizado de processamento de imagens.  
Quando uma imagem é enviada para um bucket do S3, a função Lambda é disparada, redimensiona a imagem e salva o resultado em outro bucket.

---

## 🚀 Arquitetura

1. O usuário faz upload de uma imagem no bucket `upload-imagens`.
2. O S3 dispara um evento `ObjectCreated`.
3. A função Lambda é acionada automaticamente.
4. O Lambda processa a imagem (ex: redimensiona para 200x200 usando Pillow).
5. A imagem processada é salva no bucket `imagens-processadas`.

```plaintext
[Usuário] → [S3 Bucket Upload] → [Evento] → [Lambda] → [S3 Bucket Processadas]
