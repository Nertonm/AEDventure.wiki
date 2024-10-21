# **AEDventure Wiki** 🌽

### **Tile e Tamanho**
- **Tamanho do Tile**: 64x64 pixels
- **Tamanho do Jogador**: 64x64 pixels

### **Objetos**
- **Player**: Ponto de geração inicial do jogador no mapa.
- **Door (Porta)**: Objeto que permite a transição entre mapas.
   - Cada porta tem um campo de string chamado **"path"**, que guarda o nome do mapa de destino.

### **Camadas do Mapa**
1. **Floor (Chão)**: Primeira camada renderizada, onde o jogador caminha.
2. **Door (Portas)**: Camada que contém as portas para troca de mapas.
3. **Boundary (Limites)**: Define as bordas do mapa, impedindo que o jogador ultrapasse os limites.
