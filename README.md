# Ouvir Notícia Fácil

Página simples, com letra gigante, para ajudar a população: cole o texto de uma notícia e aperte o botão grande **OUVIR** para escutar em português (pt-BR). Feita para pessoas com catarata, baixa visão ou pouca leitura.

## Usar agora

**https://sicronizdoscontas-debug.github.io/ouvir-noticia-facil/**

### Passo a passo no celular

1. Abra a notícia que você quer ouvir.
2. Segure o dedo sobre o texto, selecione e toque em **Copiar**.
3. Abra o endereço acima no navegador do celular.
4. Toque na caixa grande **Texto da notícia**, segure o dedo e toque em **Colar**.
5. Se quiser, escreva a **Fonte** e a **Data** — a página lê os dois antes da notícia.
6. Toque em **OUVIR**. Use **PAUSAR/CONTINUAR**, **PARAR**, **REPETIR** e **LIMPAR** quando precisar.
7. A velocidade **DEVAGAR**, **NORMAL** ou **RÁPIDO** fica lembrada neste aparelho para a próxima vez.
8. Para achar fácil depois, salve a página nos favoritos ou adicione à tela inicial pelo menu do navegador.

## Privacidade e segurança

- Sem login, sem cadastro, sem anúncio e sem coleta de dados pessoais.
- O texto colado fica no seu aparelho: a leitura usa a voz do próprio navegador (`speechSynthesis`), sem enviar o texto para servidor nosso. Só a velocidade escolhida fica guardada no aparelho.
- Nunca cole senha, código, CPF ou dados bancários em nenhuma página.

## Limitações

- A voz em português depende do aparelho e do navegador. Se não houver voz pt-BR, a página avisa e tenta ler com a voz disponível — se não entender: instale uma voz em português nas configurações de acessibilidade/idioma ou tente outro navegador.
- A página não busca notícias sozinha: você cola o texto. Respeite a fonte e os direitos autorais da notícia.
- Se a leitura parar no meio, aperte **OUVIR** de novo.

## Licença

MIT — veja o arquivo `LICENSE`. Quem quiser pode estudar, melhorar e reaproveitar, mantendo o aviso de copyright.

## Checklist de teste (acessibilidade)

- [ ] O botão OUVIR é achado sozinho, sem ajuda?
- [ ] A voz saiu em português ou veio o aviso de instalar voz pt-BR?
- [ ] Os botões cabem na tela estreita, sem cortar?
- [ ] Letra gigante e contraste preto/branco estão legíveis?
- [ ] Pausar/continuar, parar, repetir e limpar ficaram claros?
- [ ] A velocidade escolhida ficou lembrada ao abrir de novo?

## Como reportar teste ou erro

Abra uma issue com: aparelho e navegador, o que funcionou e o que não funcionou. **Não coloque nome, telefone, e-mail, senha ou print com dado pessoal.**

## Para quem for mexer no código

- Um commit = uma mudança pequena.
- Não quebrar letra gigante nem contraste: testar em tela estreita antes de commitar.
- Toda mudança: testar no celular (Android Chrome) antes de fechar a issue.
- Sem login, sem anúncio, sem coleta de dados. O texto colado nunca sai do aparelho.
- Mudanças registradas no `CHANGELOG.md`.
