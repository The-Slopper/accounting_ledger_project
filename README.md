# r3-go-ledger (Rodada 3 — avançada)

Livro-razão (ledger) em Go. Mantém saldos de contas, processa depósitos e
transferências concorrentes.

## Rodando

```bash
go run ledger.go
```

Bugs sutis de sincronização (escolha de lock, ordem de aquisição), atomicidade de
transação e representação monetária.
