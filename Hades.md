# Projeto

### Escopo do Projeto

**Hades** é um sistema avançado de gerenciamento de condomínios, desenvolvido utilizando Laravel e Filament, com um design multi-tenant que atende tanto a administradores quanto a moradores de condomínios. A plataforma foi projetada para fornecer uma solução completa e integrada para a gestão eficiente de propriedades, melhorando a comunicação e a administração entre todas as partes envolvidas.

### Visão Geral do Sistema

Hades é um sistema multi-tenant desenvolvido especificamente para condomínios. A arquitetura multi-tenant permite que diferentes entidades (condomínios) utilizem a mesma aplicação sem interferências entre si, garantindo segurança e privacidade dos dados.

O sistema é dividido em três painéis distintos, cada um com funcionalidades e níveis de acesso específicos:

1. **Painel de Suporte**
    - **Acesso**: Administradores do sistema.
    - **Funcionalidade**: Verificação e manutenção de toda a aplicação. Este painel permite que os administradores monitorem e gerenciem o sistema de maneira eficaz, garantindo que todos os condomínios e apartamentos estejam operando corretamente.
2. **Painel de Condomínios**
    - **Acesso**: Administradores dos condomínios.
    - **Funcionalidade**: Gestão e administração dos condomínios. Os administradores de cada condomínio podem gerenciar informações dos moradores, realizar manutenções, gerenciar reservas de áreas comuns e comunicar-se com os moradores através deste painel.
3. **Painel de Apartamentos**
    - **Acesso**: Moradores dos condomínios.
    - **Funcionalidade**: Acesso às informações e serviços do condomínio. Os moradores podem visualizar comunicados, reservar áreas comuns, registrar solicitações de manutenção e acessar outras funcionalidades específicas para os residentes.

---

### Sistema de Planos

### Descrição dos Planos

O sistema Hades oferece um modelo de assinatura simples e eficaz para condomínios, utilizando a plataforma de pagamentos Asaas para gerenciar as cobranças. Atualmente, o sistema conta com um único plano de assinatura que inclui todas as funcionalidades necessárias para a gestão eficiente do condomínio.

### Detalhes do Plano

- **Valor Mensal**: R$ 490,90
- **Período Gratuito**: 3 meses
    - Os condomínios têm a oportunidade de utilizar e testar todas as funcionalidades do sistema gratuitamente durante os primeiros três meses.

### Métodos de Pagamento

Após o período gratuito, os condomínios podem optar por diferentes métodos de pagamento para continuar utilizando o sistema:

- **Boleto Bancário**: Um método tradicional e amplamente aceito, ideal para aqueles que preferem pagamentos por meios bancários convencionais.
- **Cartão de Crédito**: Permite o pagamento automático mensal, garantindo conveniência e continuidade sem a necessidade de ações manuais a cada mês.
- **Pix**: Um método de pagamento instantâneo e moderno, que proporciona rapidez e segurança nas transações.

### Integração com Asaas

A integração com a plataforma Asaas facilita a gestão de cobranças recorrentes e pagamentos, oferecendo diversas funcionalidades:

- **Emissão de Boletos**: Geração automática de boletos bancários para cada condomínio.
- **Cobranças com Cartão de Crédito**: Processamento seguro de pagamentos com cartão de crédito.
- **Pagamentos via Pix**: Suporte a pagamentos instantâneos, aumentando a flexibilidade e conveniência para os clientes.
- **Gestão de Assinaturas**: Controle sobre os períodos de testes, ativações e renovações de assinaturas.
