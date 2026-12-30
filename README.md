# NevisFit

Aplicativo pessoal em português brasileiro, com núcleo em `index.html`.

## Conteúdo
- Painel inicial e navegação responsiva
- Registro de atividades e sugestões de movimento
- Diário alimentar educativo, sem contador de calorias, metas de peso ou dietas restritivas
- Hidratação e descanso
- Histórico e calendário
- Assistente local educativo
- Tema claro/escuro
- Backup JSON manual (exportar/importar)
- Caminhadas com GPS: distância total da sessão (ida e volta), duração, velocidade média, precisão aproximada, trilha no mapa e resumo diário da distância acumulada, sem meta obrigatória
- Ícones e arquivos PWA

## Estrutura
- `index.html`: interface, estilos e lógica principal
- `manifest.json`: instalação PWA
- `service-worker.js`: cache básico do aplicativo
- `icons/`: ícones PWA

## Executar
Abra `index.html` para testar a interface. Para GPS e instalação PWA, publique os arquivos em uma hospedagem HTTPS ou execute em localhost. O acesso à localização depende da permissão do navegador.

## Mapa e privacidade
O mapa usa Leaflet e tiles do OpenStreetMap carregados pela internet. O GPS não funciona offline de forma confiável. As caminhadas e coordenadas são armazenadas localmente no dispositivo depois que o usuário finaliza a sessão. Não há compartilhamento automático de localização. Faça backup apenas se quiser guardar esses dados.

O mapa não avalia a segurança de ruas e não recomenda rotas como sendo seguras. Escolha trajetos conhecidos, públicos e apropriados, avise um adulto responsável e respeite as regras locais.

## Limitações desta versão
- O assistente é local e educativo; ainda não há integração com IA online.
- Notificações são apenas uma solicitação de permissão; lembretes agendados precisam de implementação adicional.
- O GPS depende de HTTPS, permissão, sinal e suporte do aparelho. A precisão pode variar e o navegador pode suspender rastreamento em segundo plano.
- Não há leitura automática de passos.
# Nevisfit
