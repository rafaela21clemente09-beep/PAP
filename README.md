# Parque Inteligente – PAP

Sistema de estacionamento inteligente para parques interiores. Sensores ligados a um Arduino detetam se cada lugar está livre ou ocupado. Uma aplicação em C# recebe os dados e guarda-os numa base de dados. Esta aplicação web mostra, em tempo real e por piso, os lugares livres e ocupados.

Tem login, funciona em português e inglês e foi pensada para ser acessível a todos. Funciona no telemóvel, no tablet e no computador.

*English: web app for the Smart Parking PAP project. Shows free and taken spaces per floor in real time. Has a login, works in Portuguese and English, and is built with accessibility in mind. See "English quick start" at the end.*

## Estado do projeto

| Parte | Estado |
| --- | --- |
| Aplicação web (frontend) | Feita, em modo demonstração |
| Contas de demonstração | Feitas (só para treinar) |
| Servidor / API em C# | Por fazer |
| Base de dados | Desenhada, por criar |
| Sensores e Arduino | Por fazer |
| Ligação de todas as partes | Por fazer |
| Tornar a aplicação instalável (PWA) | Por fazer |

## Arquitetura

```
Sensores ──► Arduino ──► Aplicação C# (servidor/API) ◄──► Base de dados
                                  ▲
                          Aplicação web (esta pasta)
```

- **Hardware:** sensores [ultrassónicos / infravermelhos] ligados ao Arduino. O Arduino envia o estado de cada lugar ao computador por [cabo USB / rede].
- **Backend:** aplicação em C# que recebe os dados do Arduino, guarda-os na base de dados e responde à aplicação web.
- **Frontend:** esta pasta. HTML, CSS e JavaScript, sem frameworks.

A aplicação web **nunca fala diretamente com a base de dados**. Fala com o servidor em C#, e o servidor fala com a base de dados. Isto é obrigatório: se a página tivesse a palavra-passe da base de dados, qualquer pessoa a conseguia ver.

## Como correr

Não é preciso instalar nada. Todos os ficheiros ficam **na mesma pasta**:

```
parque/
├── index.html
├── style.css
├── i18n.js     # traduções PT e EN
├── api.js      # dados e login (aqui se liga ao servidor)
├── app.js      # interface
└── README.md
```

1. Abre a pasta no Visual Studio Code.
2. Instala a extensão **Live Server**.
3. Botão direito em `index.html` → **Open with Live Server**.

Também funciona com duplo clique no `index.html`.

## Contas de demonstração

Enquanto não há servidor, a aplicação usa contas de teste (só servem para treinar). Os dados dos lugares ficam guardados no navegador.

| Conta | Palavra-passe | Papel |
| --- | --- | --- |
| admin@parque.pt | demo1234 | Administrador: pode mudar o estado de um lugar |
| condutor@parque.pt | demo1234 | Condutor: só vê |

Quem não tem conta pode escolher **Continuar sem conta** e ver os lugares livres.

## Como ligar ao servidor

Tudo o que a aplicação lê ou escreve passa pelo ficheiro `api.js`. Para ligar ao servidor real, muda só isto no topo de `api.js`:

```js
var CONFIG = {
  apiBase: "https://o-teu-servidor/api",
  pollMs: 2000
};
```

O resto da aplicação não muda. Com `apiBase` definido, as contas de demonstração deixam de existir.

A aplicação **consulta o servidor de 2 em 2 segundos** (`pollMs`) para mostrar o estado mais recente. Se a ligação falhar, mostra um aviso e mantém os últimos dados.

### O que o servidor em C# tem de responder

| Pedido | Quem usa | Resposta |
| --- | --- | --- |
| `POST /auth/login` com `{ "email", "password" }` | Aplicação web | `{ "token": "...", "user": { "email", "name", "role" } }` |
| `GET /spots` | Aplicação web (público) | `{ "spots": [ { "id": "A1", "floor": 0, "row": 0, "col": 0, "accessible": true, "occupied": false } ] }` |
| `PATCH /spots/:id` com `{ "occupied": true }` | Administrador (com token) ou Arduino (com chave) | `204` |

`role` é `admin` ou `driver`. A planta (piso, linha e coluna de cada lugar) vem da base de dados, por isso para mudar o parque basta mudar os dados.

### Esquema da base de dados (SQL)

Exemplo em MySQL. Se usares SQL Server, os tipos mudam ligeiramente (por exemplo, `BIT` em vez de `BOOLEAN`).

```sql
CREATE TABLE users (
  id            INT AUTO_INCREMENT PRIMARY KEY,
  email         VARCHAR(150) UNIQUE NOT NULL,
  name          VARCHAR(100) NOT NULL,
  password_hash VARCHAR(255) NOT NULL,   -- nunca a palavra-passe em texto
  role          ENUM('admin', 'driver') NOT NULL
);

CREATE TABLE spots (
  id          VARCHAR(10) PRIMARY KEY,   -- "A1"
  floor       INT NOT NULL,
  row_n       INT NOT NULL,
  col_n       INT NOT NULL,
  accessible  BOOLEAN NOT NULL DEFAULT FALSE,
  occupied    BOOLEAN NOT NULL DEFAULT FALSE,
  updated_at  TIMESTAMP NULL
);

CREATE TABLE spot_events (               -- histórico, útil para o relatório
  id        INT AUTO_INCREMENT PRIMARY KEY,
  spot_id   VARCHAR(10) NOT NULL,
  occupied  BOOLEAN NOT NULL,
  at        TIMESTAMP NOT NULL,
  FOREIGN KEY (spot_id) REFERENCES spots(id)
);
```

Cada vez que um lugar muda, o servidor atualiza `spots` e acrescenta uma linha em `spot_events`. Com o histórico podes mostrar no relatório gráficos de ocupação por hora.

> Nota: a aplicação web usa os nomes `row` e `col`. Como `row` pode ser palavra reservada em algumas bases de dados, o esquema usa `row_n` e `col_n`. O servidor deve devolver `row` e `col` no JSON.

### O Arduino e a base de dados

O Arduino não escreve na base de dados. Quando um sensor muda, envia o novo estado à aplicação em C#, que o valida e o guarda. O pedido `PATCH /spots/:id` aceita também uma **chave de dispositivo** própria, diferente das contas de utilizadores.

### Segurança (para escrever no relatório)

- Palavras-passe guardadas com hash (bcrypt ou argon2), nunca em texto.
- O servidor valida o `token` em cada pedido de escrita e confirma que o papel é `admin`.
- Usar `https` e limitar as origens permitidas (CORS).
- A página não guarda dados pessoais além do email e do nome.
- As contas de demonstração do `api.js` só existem para treinar e desaparecem quando se liga o servidor.

## Mudar idiomas

Em `i18n.js`, copia o bloco `en`, muda a chave para o código do idioma (por exemplo `es`), traduz os valores e preenche `langName`. O idioma aparece sozinho no seletor. Neste momento existem **português e inglês**.

## Acessibilidade

Ligação "saltar para o conteúdo", navegação só com teclado, foco visível, lugares com cor **e** ícone **e** texto, vista em lista para leitores de ecrã, avisos quando um lugar muda, letra maior, alto contraste, erros do login lidos pelo leitor de ecrã, botões com pelo menos 44 px e respeito pela opção "reduzir animações".

## Transformar em app

Para o utilizador poder instalar a aplicação no telemóvel ou tablet ("Adicionar ao ecrã principal"):

- [ ] Criar `manifest.json` (nome, ícones, cor do tema)
- [ ] Criar um *service worker* simples
- [ ] Ligar o manifest no `index.html`
- [ ] Servir tudo por `https`

## Testes a fazer (para o relatório)

- [ ] Telemóvel e computador, em Chrome e Firefox
- [ ] Só com teclado (Tab, Enter)
- [ ] Leitor de ecrã (NVDA no Windows, VoiceOver no iPhone)
- [ ] Alto contraste e letra maior
- [ ] Lighthouse do Chrome (acessibilidade)
- [ ] Login com dados certos e errados
- [ ] Tempo entre estacionar um carro e a aplicação atualizar
- [ ] 5 a 10 pessoas a experimentarem e a dar opinião

## Próximos passos

- [ ] Montar o circuito com Arduino e sensores
- [ ] Programar o Arduino para ler os sensores e enviar os dados
- [ ] Escrever o servidor em C# (login, listar lugares, mudar lugar)
- [ ] Criar a base de dados
- [ ] Ligar a aplicação web ao servidor (`apiBase`)
- [ ] Tornar a aplicação instalável (PWA)
- [ ] Criar conta e recuperar palavra-passe (extra)
- [ ] Histórico de ocupação com gráfico (extra)

## English quick start

Put all files in one folder and open `index.html` with the VS Code Live Server extension (or just double-click it). Use the selector at the top to switch language. Demo accounts: `admin@parque.pt` / `demo1234` (can change a space) and `condutor@parque.pt` / `demo1234` (view only); or continue without an account. To use a real database, set `apiBase` in `api.js` to your server; it must provide `POST /auth/login`, `GET /spots` and `PATCH /spots/:id` as described above. The page never talks to the database directly.


O Tim é chato!!!!!!!!!!!1