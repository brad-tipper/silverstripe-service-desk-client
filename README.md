> **Beta:** this repo is considered beta and should not be used in production.

# service-desk-client

TanStack Query hooks for the [silverstripe-service-desk](https://github.com/brad-tipper/silverstripe-service-desk) API, on top of [silverstripe-restful-framework-client](https://github.com/brad-tipper/silverstripe-restful-framework-client).

- `@brad-tipper/service-desk-client/tickets` - `createTicketHooks(api)`: `useTickets`, `useTicket`, `useCreateTicket`, `useAddTicketNote`, `useSetTicketStatus`, plus ticket types, labels and limits.
- `@brad-tipper/service-desk-client/contact` - `createContactHooks(api)`: `useSendContact`, `useSendFeedback`.

Pass your app's generated SDK (`api`). Install (public repo, pin a tag):

    npm i github:brad-tipper/service-desk-client#v0.1.0
