# Desbravador Hotels

Site de hotéis em React com busca, detalhes de cada hotel, escolha de quartos e um fluxo de reserva em etapas (dados do hóspede, pagamento e resumo). Os dados dos hotéis vêm de uma API de teste, e o fluxo de reserva roda só no navegador.

🔗 **Demo:** [desbravador-hotels.vercel.app](https://desbravador-hotels.vercel.app)

## Estado das funcionalidades

| Funcionalidade | Status |
|---|---|
| Listagem de hotéis, com busca e filtro de cidade | Implementado |
| Página de detalhes do hotel, com galeria, comodidades e descrição | Implementado |
| Escolha de quartos por hotel | Implementado |
| Fluxo de reserva em etapas: hóspede, pagamento e resumo | Implementado no navegador |
| Busca salva no `localStorage` | Implementado |
| Envio de reserva para um backend | Planejado. Não há backend de reservas. |
| Integração com gateway de pagamento | Planejado. O formulário de pagamento não envia dados a nenhum serviço. |

## Tecnologias

- React 19, com Create React App (`react-scripts` 5)
- React Router 6, para as rotas
- React Datepicker e `date-fns`, para as datas da reserva
- `react-input-mask`, para máscaras de CPF, cartão e telefone
- React Icons
- Testes com Testing Library e Jest DOM

## Arquitetura

- **`src/services/hotelService.js`:** busca os hotéis no MockAPI, que é uma API de teste.
- **`src/mock/hotelsMock.js`:** dados de exemplo, usados como base de desenvolvimento.
- **`src/context/ReservationContext.jsx`:** guarda a reserva em andamento enquanto o usuário passa pelas etapas.
- **`src/router.jsx`:** define as rotas do site.
- **`src/pages`:** telas de busca, detalhes, quartos e as três etapas da reserva.
- **`src/components`:** peças reutilizáveis, como `HotelCard`, `RoomCard`, `SearchBar`, `Stepper` e a galeria.

```
src/
├── components/   # cards, galeria, barra de busca e etapas
├── context/      # estado da reserva
├── mock/         # dados de exemplo
├── pages/        # telas e etapas da reserva
├── services/     # chamadas à API de hotéis
└── router.jsx    # rotas
```

## Como executar

Pré-requisito: Node.js 18 ou superior.

```bash
git clone https://github.com/joaoalexandre2/desbravador-hotels.git
cd desbravador-hotels
npm install
npm start
```

O site abre em `http://localhost:3000`.

Para rodar os testes:

```bash
npm test
```

Para gerar o build de produção:

```bash
npm run build
```

## Limitações conhecidas

- **Dados externos:** os hotéis vêm de um MockAPI público. Se esse serviço sair do ar, a listagem não carrega.
- **Reserva sem backend:** a reserva existe só no navegador. Recarregar a página pode perder o que foi preenchido.
- **Pagamento não integrado:** os dados do cartão não são enviados nem validados por um serviço de pagamento.
- **Rotas repetidas:** `src/router.jsx` tem definições de rotas repetidas, restos de versões anteriores. Limpar esse arquivo é o próximo passo de manutenção.
- **Testes:** a configuração de testes existe, mas o projeto não tem uma suíte de testes que cubra o fluxo de reserva.

## Funcionalidades futuras

- Backend próprio para hotéis e reservas, com disponibilidade real de quartos por datas.
- Integração com um gateway de pagamento em modo de teste.
- Testes do fluxo de reserva de ponta a ponta.
