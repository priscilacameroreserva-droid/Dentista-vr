# DENTISTA VR

Protótipo web para consultório odontológico em 3D.

## Como testar
1. Publique este repositório pelo GitHub Pages (Settings > Pages > Deploy from a branch > main > /root).
2. Abra `index.html` no primeiro celular e entre no consultório.
3. Anote o código de seis dígitos mostrado na tela.
4. No segundo celular, abra `controle.html`, digite o código e conecte.
5. Toque em **Ativar rastreamento espacial 6DOF** se o aparelho/navegador oferecer WebXR AR.

A conexão entre os celulares usa PeerJS/WebRTC e requer internet. O rastreamento 6DOF depende de suporte de posicionamento espacial pelo navegador e aparelho. Se não houver suporte, o giroscópio fornece apenas orientação 3DOF; não é posicionamento 6DOF real.

## Controles
- Celular VR: WASD/arraste e controle PS4 (quando reconhecido pelo navegador).
- Segundo celular: posição/rotação rastreadas em AR quando disponível; botão de segurar ferramenta e seleção de instrumentos.

Este é um protótipo inicial: o paciente, a boca e os instrumentos são modelos 3D simplificados; os procedimentos odontológicos ainda serão desenvolvidos.
