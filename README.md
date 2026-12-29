# VoyageTrack - prototipo mobile

Aplicativo React Native + Expo para Android e iPhone.

## Rodar
1. Instale Node.js LTS e o aplicativo Expo Go no celular.
2. Abra esta pasta no terminal.
3. Execute `npm install` e `npx expo start`.
4. Escaneie o QR code no Expo Go (Android) ou Camera/Expo Go (iPhone).

## Funcionalidades implementadas
- Mapa interativo, pins por categoria e busca nos destinos cadastrados.
- Cadastro de destinos com coordenadas, categoria, comentario e nota.
- Passaporte com carimbos dos lugares visitados.
- Tema claro/escuro e persistencia local via AsyncStorage.
- Botao surpresa com sugestoes predefinidas.

## Limitacoes da versao 0.1
- Sem login, nuvem, upload de fotos, avaliacoes da comunidade ou busca global de locais.
- Descoberta aleatoria nao utiliza localizacao do dispositivo ainda.
- Para adicionar um destino, informe latitude e longitude manualmente.
- Dados ficam somente neste aparelho; limpar dados do app apaga registros.
- Nao foi testado em aparelhos fisicos neste ambiente.
