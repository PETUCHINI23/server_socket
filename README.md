# Socket-Server

Servidor Express + Socket.IO que retransmite en tiempo real los cambios de órdenes (`comanda`),
ventas (`grafica`) y usuarios (`usuario`).

```bash
npm install
npx tsc          # genera dist/ (o "tsc -w" para modo observación)
node dist/       # o: nodemon dist/
```

El puerto por defecto es 3000 (variable de entorno `PORT`).
