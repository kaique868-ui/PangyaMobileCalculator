# Pangya Mobile Calculator — protótipo 0.1

## O que já está incluído
- Projeto Android nativo em Kotlin.
- Permissão de sobreposição e janela flutuante arrastável.
- Força base editável.
- Bônus de card e açaí editáveis.
- Regra acordada: força normal = base; força especial = base + card + açaí.
  Exemplo: 244y normal; 244 + 2 + 10 = 256y especial.
- Consulta de compensações históricas de terreno para os percentuais tabelados.
- Calibrador manual PB -> pixels.

## Limitações importantes
- Este é o código-fonte inicial, não um APK compilado.
- OCR/captura automática ainda não implementados.
- Fórmulas completas de HWI, quebra da bola, Green slope e potência ainda não foram integradas.
- Os valores de terreno são referências comunitárias históricas e precisam ser validados no servidor Mobile.
- Não há interpolação para percentuais não presentes na tabela.
- O conversor PB/pixels depende de uma medição real no aparelho.

## Como abrir
1. Abra a pasta no Android Studio.
2. Aguarde a sincronização do Gradle.
3. Compile e instale no Android.
4. Abra o app e conceda "Exibir sobre outros apps".
5. Toque em "Abrir calculadora flutuante".
6. Arraste pelo cabeçalho.

## Próximas etapas
1. Validar o comportamento da janela sobre Pangya Mobile.
2. Calibrar a mira com movimentos reais e medir pixels por PB.
3. Implementar leitura de vento e quebra por captura de tela (MediaProjection).
4. Integrar e validar tabelas HWI, altura, Green e terreno.
