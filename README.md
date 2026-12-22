# Cabine de Natal — Mansão dos Cats

Experiência gratuita de fotos natalinas, com processamento local e convite voluntário de apoio à ONG. Projeto de Produto e Growth. HTML, CSS e JavaScript sem dependências externas.

## Publicação
1. Extraia o ZIP. Crie um repositório no GitHub e envie os **conteúdos** desta pasta, incluindo as pastas 3_fotos e 4_fotos.
2. No Vercel, importe o repositório. Framework: Other. Root: ./; sem comando de build; saída na raiz.
3. Antes da divulgação, confirme a URL pública, Pix e beneficiário no objeto CONFIG do index.html. Sem Pix confirmado, o botão fica oculto. Adicione musica.mp3 autorizada na raiz.
4. Teste pelo endereço HTTPS, inclusive câmera, galeria, exportação e compartilhamento em Android e iOS.

## Pendências e decisões
- A abertura incluída é o GIF mobile disponível, com 1 segundo de duração original; substitua pelo GIF aprovado de 10 segundos se necessário. Não foi reanimado.
- As molduras originais têm resolução baixa (aprox. 160 × 490 px). As janelas transparentes foram identificadas individualmente. Exportação ampliada 5x; não recupera detalhes ausentes. Texto editável em faixa inferior para preservar arte e marca existentes.
- Música não fornecida; clique e impressão são sons sintetizados. Fontes locais aproximam estilos, sem fonte pixel dedicada.
- Sem analytics, backend ou automação de comentários. Configurar comentário CABINE → DM separadamente.
- Teste de sintaxe JavaScript realizado; testes reais de câmera e dispositivos ainda pendentes.

## Portfólio
Documentar problema, hipótese, jornada, benchmark, decisões, métricas e resultados reais após lançamento. Não confundir cópia de Pix com doação ou clique em compartilhar com publicação efetiva.


## Evolução: interface híbrida mobile first
Ilustrações WebP independentes de textos e controles HTML, layout em uma coluna por padrão e duas colunas em telas a partir de 760 px. Mantidas as 16 molduras, captura 3:2, edição e exportação. Fotos processadas localmente. Pix depende de confirmação da ONG; trilha musical opcional não incluída.


## Redesign ilustrado
Arte original com áreas clicáveis proporcionais, composição vertical para celulares e identidade natalina nas demais etapas. A câmera e a personalização continuam em HTML. Testar em Chrome e Safari reais antes de divulgar. Pix depende de confirmação da ONG.


### Atualização visual
Fundo azul uniforme, elementos PNG separados, layout responsivo e neve CSS com suporte a movimento reduzido.


### Refinamento visual e apoio voluntário
- Cabine sem tirinha estática; GIF reduzido e reposicionado.
- Rodapé com informação de gratuidade e privacidade.
- Pix e link de apadrinhamento na página inicial e na personalização.
- Confirme o destinatário no aplicativo bancário antes de doar.

### Trilha natalina
Jingle Bells, composição em domínio público, gravação sintetizada própria. A música inicia após interação do visitante, conforme as políticas do navegador. Controle de som no cabeçalho.
