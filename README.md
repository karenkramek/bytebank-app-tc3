# Tech Challenge - Fase 3 - Grupo 9 - 4FRNT

ByteBank: Aplicação Mobile, utilizando React Native (Expo), Firebase Storage e Cloud Firestore.

[![Expo](https://img.shields.io/badge/Expo-%7E54.0.13-000000?style=flat&logo=expo&logoColor=white)](https://expo.dev/)
[![React Native](https://img.shields.io/badge/React_Native-0.81.4-61DAFB?style=flat&logo=react&logoColor=white)](https://reactnative.dev/)
[![Firebase Storage](https://img.shields.io/badge/Firebase_Storage-Storage-FFA611?style=flat&logo=firebase&logoColor=white)](https://firebase.google.com/products/storage)
[![Cloud Firestore](https://img.shields.io/badge/Cloud_Firestore-Database-FFA611?style=flat&logo=firebase&logoColor=white)](https://firebase.google.com/products/firestore)

## O que é o ByteBank?

O ByteBank é uma aplicação financeira desenvolvida como desafio no desenvolvimento Mobile do Tech Challenge, Fase 3, do curso de pós-graduação em Front-End Engineering da FIAP.

## Contexto do Projeto

- 🔗 [Repositório Fase 1](https://github.com/karenkramek/bytebank-fiap)
- 🔗 [Repositório Fase 2](https://github.com/karenkramek/fiap-tech-challenge-2)

## 📋 Gestão de Projeto

- 📊 [Trello (Fase 3)](https://trello.com/b/YkdMifCT/fase-3)
- 🎨 Figma (Fase 3): TBD
- 📹 Vídeo de Apresentação (Fase 3): TBD

## 💻 Ambiente de Desenvolvimento

- **Pré-requisitos**: ter o `Node.js` e `npm` (ou `yarn`) instalados; `expo-cli` é opcional (usamos `npx expo`). Se for testar via USB, instale o `Android Platform Tools` (ADB).
- **Instalar dependências**: abra um terminal no diretório do projeto e execute:

```bash
npm install
# ou
yarn
```

## Como Executar a Aplicação

- **Iniciar o servidor de desenvolvimento (Expo)**:

```bash
npm run start
# ou
npx expo start
```

- **Testar no Android com Expo Go**:
  - Instale `Expo Go` no celular (Google Play).
  - Certifique-se que computador e celular estão na mesma rede Wi‑Fi; no painel do Expo escolha `LAN` para melhor desempenho. Se não for possível, escolha `Tunnel`.
  - No painel do Expo (ou no terminal) haverá um QR Code — abra `Expo Go` → `Scan QR Code` e aponte a câmera.

- **Testar via USB/adb**:
  - Ative a depuração USB no Android e conecte o cabo.
  - Verifique o dispositivo com `adb devices`.
  - Execute no terminal:

```bash
npm run android
# ou, após `npx expo start`, pressione `a` no terminal para abrir no dispositivo/emulador
```

- **Rodar no navegador** (opcional):

```bash
npm run web
```

- **Gerar builds/instaláveis (opcional)**: Para gerar APK/AAB use `eas build` (requer configuração) ou prebuild + gradle:

```bash
# exemplo rápido (requer configuração do EAS ou prebuild):
npx expo prebuild
npx expo run:android
```

- **Dicas rápidas de troubleshooting**:
  - Se o QR não for lido, altere para `Tunnel` no Expo Dev Tools.
  - Se o app não atualiza, feche e reabra `Expo Go` ou limpe o cache com `npx expo start -c`.
  - Se `adb devices` não lista o aparelho, verifique permissões/cabo e as ferramentas do Android.

## 👥 **Integrantes do Grupo**

| Nome                                            | Email                                                         | RM                                          |
|-------------------------------------------------|---------------------------------------------------------------|---------------------------------------------|
| Fernanda Raquel Campos Jiacinto                 | [fernanda.frcj@gmail.com](mailto:fernanda.frcj@gmail.com)     | [366526](mailto:RM366526@fiap.com.br)       |
| Kaique Kenichi Furukawa Endo                    | [kaiquefurukawa@gmail.com](mailto:kaiquefurukawa@gmail.com)   | [366448](mailto:RM366448@fiap.com.br)       |
| Karen Cristina Kramek                           | [kakakramek@gmail.com](mailto:kakakramek@gmail.com)           | [361140](mailto:RM361140@fiap.com.br)       |
| Tatiane Gabrielle Marçal Rodrigues da Costa     | [tatiane.costa@alura.com.br](mailto:tatiane.costa@alura.com.br) | [365215](mailto:RM365215@fiap.com.br)     |
