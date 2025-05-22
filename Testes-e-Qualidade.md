A qualidade do aplicativo Imperium Remoto é assegurada por meio de práticas sólidas de testes automatizados, testes manuais e validações contínuas ao longo do ciclo de desenvolvimento. Esta seção descreve as estratégias adotadas para garantir que o sistema seja confiável, estável e funcional.

Tipos de Testes Realizados
Testes Unitários

Verificam partes pequenas do código, como funções e métodos.

Usados tanto no backend (Java) quanto no frontend (React Native).

Testes de Integração

Garantem que diferentes partes do sistema funcionam bem juntas, como API e banco de dados.

Testes de Interface (UI)

Validação visual do aplicativo, garantindo que as telas aparecem corretamente e os botões funcionam.

Testes Manuais

Realizados em celulares reais e emuladores.

Incluem ações como login, cadastro, adicionar produtos ao carrinho e finalizar compras.

Ferramentas Usadas
Jest e React Testing Library – Testes do app mobile.

JUnit e Mockito – Testes do backend em Java.

Postman – Testes das APIs.

Expo Go – Para rodar o app em celulares Android/iOS durante os testes manuais.

Boas Práticas
Testes são rodados antes de cada nova versão do app.

Código revisado por outros membros da equipe.

Cuidados com segurança, desempenho e usabilidade durante os testes.

Resultados Esperados
Aplicativo sem erros graves.

Boa experiência para o usuário.

Funcionalidades funcionando corretamente em diversos dispositivos.