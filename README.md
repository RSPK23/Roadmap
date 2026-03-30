# Roadmap
App
Roadmap de Desenvolvimento — PWA Plantão HealthLab (v2.0)

Autor: Manus AI
Data: 30 de Março de 2026
Versão: 2.0 — Inclui fluxo de Passagem de Plantão e Checklist Expandido
Status: Pronto para Execução




Resumo Executivo

Este documento detalha o plano de desenvolvimento completo do Plantão HealthLab, desde a configuração inicial do ambiente até a entrega do MVP funcional nas mãos dos primeiros médicos beta testers. O roadmap foi redesenhado na versão 2.0 para incorporar duas mudanças estruturais solicitadas pelo fundador: a Etapa 0 de Passagem de Plantão (foto da planilha → extração automática de leitos → seleção dos "meus pacientes") e a expansão do checklist clínico de 5 para 12 campos (incluindo acompanhante, mobilidade, queixa álgica, acessos venosos, feridas/curativos e antibióticos).

O desenvolvimento está dividido em 5 sprints de 4-5 dias úteis cada, totalizando 5 semanas (23 dias úteis). A sprint adicional (em relação à v1.0) acomoda a complexidade da extração de planilhas e do checklist expandido sem comprometer a qualidade.




Visão Geral das Sprints

Sprint
Nome
Foco Principal
Duração
Entrega Principal
1
Fundação
Infraestrutura, PWA, autenticação, layout
5 dias
App instalável com login e navegação
2
Passagem de Plantão
Câmera, extração de planilha, seleção de leitos
5 dias
Foto da planilha → lista de leitos funcional
3
Motor de IA
Extração de vitais e labs, validação, formatação
5 dias
Foto de controles/labs → texto formatado
4
Checklist e Evolução
Formulário de 12 campos, geração de texto, exportação
4 dias
Fluxo completo: planilha → fotos → checklist → evolução → copiar
5
Polimento e Beta
LGPD, onboarding, deploy, testes reais
4 dias
MVP pronto para beta com 5-10 médicos







Sprint 1 — Fundação (Dias 1 a 5)

A primeira sprint foca exclusivamente em montar a base técnica sobre a qual todo o produto será construído. Nenhuma funcionalidade de negócio é implementada aqui — o objetivo é garantir que o esqueleto do aplicativo esteja sólido, instalável e com autenticação funcional.

Dia 1: Setup do Projeto e Toolchain

O primeiro dia é dedicado à criação do repositório e configuração do ambiente de desenvolvimento. O desenvolvedor deve inicializar um projeto React 19 com Vite, configurar o TypeScript, o Tailwind CSS 4 e o ESLint. A estrutura de pastas deve seguir o padrão modular:

Plain Text


plantao-healthlab-app/
├── src/
│   ├── pages/           # Telas do app (Login, Camera, Checklist, Result)
│   ├── components/      # Componentes reutilizáveis (Header, Button, Modal)
│   ├── services/        # Integrações externas (OpenAI, Supabase)
│   ├── hooks/           # Custom hooks (useCamera, useAuth, useExtraction)
│   ├── utils/           # Funções utilitárias (formatters, validators)
│   ├── types/           # TypeScript interfaces e types
│   ├── contexts/        # React contexts (AuthContext, ShiftContext)
│   ├── stores/          # Zustand stores (patientStore, shiftStore)
│   └── constants/       # Constantes (ranges fisiológicos, abreviações)
├── public/
│   ├── manifest.json    # PWA manifest
│   └── icons/           # Ícones do app (192x192, 512x512)
├── supabase/
│   └── functions/       # Edge Functions (proxy para OpenAI)
└── .env.local           # Variáveis de ambiente (chaves de API)



Tarefas específicas:

1.
Criar o repositório no GitHub (privado).

2.
Inicializar o projeto com pnpm create vite@latest (template React + TypeScript).

3.
Instalar dependências base: tailwindcss, wouter (routing), zustand (state management), @supabase/supabase-js, framer-motion (animações).

4.
Configurar o tsconfig.json com path aliases (@/components, @/services, etc.).

5.
Criar o arquivo .env.local com placeholders para VITE_SUPABASE_URL, VITE_SUPABASE_ANON_KEY.

6.
Fazer o primeiro commit: "chore: initial project setup".

Entrega do Dia 1: Projeto rodando localmente com pnpm dev, exibindo uma tela em branco com o texto "Plantão HealthLab" centralizado.




Dia 2: Configuração do PWA (Manifest + Service Worker)

O segundo dia transforma o site em um Progressive Web App instalável. Isso é fundamental porque o médico precisa acessar o app como um ícone na tela do celular, sem depender de abrir o navegador e digitar uma URL.

Tarefas específicas:

1.
Criar o manifest.json com os metadados do app:

•
name: "Plantão HealthLab"

•
short_name: "Plantão"

•
start_url: "/"

•
display: "standalone"

•
background_color: "#F5F4F0"

•
theme_color: "#000000"

•
icons: array com ícones de 192x192 e 512x512 pixels



2.
Gerar os ícones do app a partir do logo HealthLab.

3.
Instalar e configurar o plugin vite-plugin-pwa:

Bash


pnpm add -D vite-plugin-pwa





4.
Configurar o vite.config.ts com o plugin PWA (registerType: 'autoUpdate', workbox com globPatterns).

5.
Adicionar meta tags para iOS (apple-mobile-web-app-capable, apple-mobile-web-app-status-bar-style).

6.
Testar a instalação do PWA no Chrome DevTools (Application > Manifest > Install).

Entrega do Dia 2: App instalável na tela inicial do celular (Android e iOS), com ícone e splash screen corretos.




Dia 3: Supabase — Projeto, Auth e Banco de Dados

O terceiro dia configura toda a camada de backend-as-a-service usando o Supabase. O Supabase fornece autenticação, banco de dados PostgreSQL e Row-Level Security (RLS) — tudo no free tier (até 50.000 usuários) 
.

Tarefas específicas:

1.
Criar um novo projeto no Supabase Dashboard.

2.
Copiar a SUPABASE_URL e a SUPABASE_ANON_KEY para o .env.local.

3.
Configurar a autenticação (Email/Password + Google OAuth).

4.
Criar as tabelas no banco de dados:

SQL


-- Tabela de perfis de médicos
CREATE TABLE profiles (
  id UUID REFERENCES auth.users(id) PRIMARY KEY,
  full_name TEXT,
  crm TEXT,
  specialty TEXT,
  invertexto_url TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Tabela de configurações do usuário
CREATE TABLE user_settings (
  id UUID REFERENCES auth.users(id) PRIMARY KEY,
  show_advanced_labs BOOLEAN DEFAULT FALSE,
  default_template TEXT DEFAULT 'medico',
  auto_copy BOOLEAN DEFAULT TRUE,
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Habilitar RLS
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE user_settings ENABLE ROW LEVEL SECURITY;

-- Políticas: cada usuário só vê seus próprios dados
CREATE POLICY "Users can view own profile" ON profiles FOR SELECT USING (auth.uid() = id);
CREATE POLICY "Users can update own profile" ON profiles FOR UPDATE USING (auth.uid() = id);
CREATE POLICY "Users can insert own profile" ON profiles FOR INSERT WITH CHECK (auth.uid() = id);
CREATE POLICY "Users can view own settings" ON user_settings FOR SELECT USING (auth.uid() = id);
CREATE POLICY "Users can update own settings" ON user_settings FOR UPDATE USING (auth.uid() = id);
CREATE POLICY "Users can insert own settings" ON user_settings FOR INSERT WITH CHECK (auth.uid() = id);




Decisão arquitetural: Nenhum dado de paciente é armazenado no Supabase. As tabelas guardam apenas o perfil e preferências do médico. Os dados clínicos existem apenas em memória (React state) e são descartados ao fechar o app.

Entrega do Dia 3: Supabase configurado com auth funcional e tabelas criadas.




Dia 4: Telas de Autenticação (Login + Cadastro)

Tarefas específicas:

1.
Criar src/pages/Login.tsx com campos de e-mail/senha, botão "Entrar com Google" e link para cadastro. Incluir aviso de LGPD no rodapé.

2.
Criar src/pages/Register.tsx com campos: Nome completo, E-mail, Senha, CRM (opcional). Ao criar conta, inserir automaticamente o perfil na tabela profiles.

3.
Criar src/contexts/AuthContext.tsx com gerenciamento de sessão (onAuthStateChange do Supabase).

4.
Criar src/components/ProtectedRoute.tsx que redireciona para /login se não autenticado.

5.
Configurar as rotas no src/App.tsx.

Entrega do Dia 4: Fluxo completo de login/cadastro funcional.




Dia 5: Layout Principal e Navegação

O quinto dia constrói o shell do aplicativo — a estrutura de navegação mobile-first com abas na parte inferior da tela.

Tarefas específicas:

1.
Criar src/components/AppShell.tsx com header fixo (logo + menu) e bottom navigation com 3 abas:

•
Plantão (ícone de lista) — tela principal com os leitos do plantão atual.

•
Câmera (ícone de câmera) — captura de fotos (passagem, vitais, labs).

•
Perfil (ícone de pessoa) — configurações do médico.



2.
Criar as páginas placeholder para cada aba.

3.
Implementar a ProfilePage.tsx funcional: exibir nome, e-mail, campo para URL do Invertexto, botão "Sair".

4.
Aplicar a identidade visual HealthLab (fundo gelo #F5F4F0, textos em preto, acentos coral #f4836f, fontes Playfair Display + Raleway).

5.
Testar em dispositivo móvel real ou Chrome DevTools com emulação.

Entrega da Sprint 1: PWA instalável com login funcional, navegação por abas e identidade visual HealthLab aplicada.




Sprint 2 — Passagem de Plantão (Dias 6 a 10)

A segunda sprint implementa a feature mais inovadora do produto: a extração automática de dados da planilha de passagem de plantão. Essa é a "Etapa 0" do fluxo — o ponto de partida do plantão do médico.

Dia 6: Módulo de Câmera (Captura de Fotos)

Tarefas específicas:

1.
Criar o hook src/hooks/useCamera.ts:

•
Solicitar permissão de câmera via getUserMedia.

•
Abrir stream de vídeo (câmera traseira preferencial).

•
Capturar frame como base64 (JPEG, qualidade 0.85).

•
Gerenciar estado (permissionGranted, isCapturing, error).



2.
Criar src/components/CameraView.tsx:

•
Feed da câmera em tela cheia.

•
Botão circular de captura na parte inferior.

•
Botão de trocar câmera (frontal/traseira).

•
Overlay com guia visual: retângulo tracejado indicando onde posicionar a tela/planilha.



3.
Criar src/components/PhotoPreview.tsx:

•
Exibir a foto capturada em tela cheia.

•
Botões: "Usar esta foto" e "Tirar outra".



4.
Criar o componente de seleção de tipo de foto:

•
Ao abrir a câmera, o médico escolhe o que vai fotografar:

•
Planilha de Passagem (ícone de tabela)

•
Controles / Sinais Vitais (ícone de coração)

•
Exames Laboratoriais (ícone de tubo de ensaio)



•
Essa seleção determina qual prompt será enviado para a IA.



Entrega do Dia 6: Câmera funcional no PWA com seleção de tipo de foto.




Dia 7: Integração OpenAI — Extração de Planilha de Passagem

O sétimo dia implementa a extração de dados da planilha de passagem de plantão. Esta é a feature nova mais impactante do produto.

Tarefas específicas:

1.
Criar a Supabase Edge Function supabase/functions/extract/index.ts:

•
Recebe: { image: string (base64), type: 'handoff' | 'vitals' | 'labs' }

•
Retorna: JSON estruturado conforme o tipo.

•
A chave da OpenAI fica no servidor (Edge Function), nunca no frontend.



2.
Definir o prompt de extração da planilha de passagem:


"Analise esta foto de uma planilha de passagem de plantão de um hospital brasileiro. A planilha pode estar em formato Excel, tabela impressa ou até manuscrita. Extraia TODOS os leitos visíveis com os seguintes dados (quando disponíveis): número do leito, nome do paciente, idade ou data de nascimento, data de internação, hipótese diagnóstica (HD), antecedentes pessoais (AP), antibióticos em uso (com dia do antibiótico, se disponível) e conduta/pendências. Se algum campo não estiver visível, retorne null para aquele campo. Retorne APENAS JSON válido no formato: { beds: [{ bed_number, patient_name, age, admission_date, diagnosis, history, antibiotics: [{ name, day }], pending }] }"

1.
Definir a interface TypeScript:

TypeScript


interface HandoffExtraction {
  beds: Array<{
    bed_number: string;
    patient_name: string | null;
    age: string | null;
    admission_date: string | null;
    diagnosis: string | null;
    history: string | null;
    antibiotics: Array<{ name: string; day: number }> | null;
    pending: string | null;
  }>;
}





2.
Criar o serviço src/services/extraction.ts com a função extractHandoff(base64Image).

3.
Testar com a imagem real da planilha de passagem da PoC (dados do leito 405-3 e 405-4 visíveis nas fotos originais).

Entrega do Dia 7: Foto da planilha → JSON com todos os leitos extraídos.




Dia 8: Tela de Seleção de Leitos

O oitavo dia implementa a interface onde o médico seleciona quais leitos são de sua responsabilidade.

Tarefas específicas:

1.
Criar src/pages/BedSelectionPage.tsx:

•
Exibir a lista de leitos extraídos como cards com checkbox.

•
Cada card mostra: número do leito, nome do paciente, HD (se disponível).

•
Botão "Selecionar Todos" / "Desmarcar Todos".

•
Botão "Selecionar Intervalo" (ex: 118 a 127) — o médico digita o range.

•
Botão "Confirmar Seleção" (verde-lima, destaque visual).



2.
Criar o store principal do plantão com zustand:

TypeScript


interface ShiftStore {
  // Dados do plantão
  patients: Map<string, PatientData>;
  currentBed: string | null;
  
  // Ações da passagem de plantão
  setBedsFromHandoff: (beds: HandoffExtraction['beds']) => void;
  selectBeds: (bedNumbers: string[]) => void;
  
  // Ações por paciente
  selectPatient: (bed: string) => void;
  addPhotos: (bed: string, photos: string[], type: 'vitals' | 'labs') => void;
  setVitals: (bed: string, vitals: VitalsExtraction) => void;
  setLabs: (bed: string, labs: LabExtraction) => void;
  setChecklist: (bed: string, checklist: ChecklistData) => void;
  
  // Exportação
  getEvolution: (bed: string) => string;
  getAllEvolutions: () => string;
  
  // Limpeza
  clearAll: () => void;
}





3.
Criar a interface PatientData:

TypeScript


interface PatientData {
  bed_number: string;
  patient_name: string | null;
  age: string | null;
  admission_date: string | null;
  dih: number | null;           // calculado automaticamente
  diagnosis: string | null;
  antibiotics: Array<{ name: string; day: number }> | null;
  pending: string | null;
  
  // Dados extraídos (preenchidos depois)
  vitals: VitalsExtraction | null;
  labs: LabExtraction | null;
  checklist: ChecklistData | null;
  
  // Status
  status: 'pending' | 'in_progress' | 'complete';
}





4.
Após a confirmação, redirecionar para o Dashboard do Plantão.

Entrega do Dia 8: Tela de seleção de leitos funcional. O médico seleciona seus pacientes e o app monta a lista.




Dia 9: Dashboard do Plantão (Lista de Leitos)

O nono dia implementa a tela principal do app — o dashboard que mostra todos os leitos do médico com seus respectivos status.

Tarefas específicas:

1.
Criar src/pages/ShiftDashboard.tsx:

•
Lista de cards, um por leito selecionado.

•
Cada card mostra:

•
Número do leito (grande, destaque).

•
Nome do paciente e HD (se disponível, texto menor).

•
Ícones de status: câmera de vitais (verde se feito), câmera de labs (verde se feito), checklist (verde se feito).

•
Indicador geral: "Pendente" (coral) / "Completo" (verde-lima).



•
Ao tocar no card, abre a tela do paciente.



2.
Criar src/pages/PatientPage.tsx:

•
Header com número do leito e nome do paciente.

•
Seções:

•
Dados da Passagem (colapsável): HD, AP, ATB, Pendências — extraídos da planilha.

•
Controles (Vitais): Botão "Tirar Foto" ou preview dos dados extraídos.

•
Labs: Botão "Tirar Foto" ou preview dos dados extraídos.

•
Checklist: Formulário de 12 campos (implementado na Sprint 3).

•
Evolução: Preview do texto gerado (implementado na Sprint 3).





3.
Implementar a navegação: Dashboard → PatientPage → Câmera → volta para PatientPage.

4.
Adicionar o botão "Iniciar Novo Plantão" no dashboard (limpa todos os dados e volta para a câmera de passagem).

5.
Adicionar indicador de progresso no header: "4 de 10 pacientes completos".

Entrega do Dia 9: Dashboard do plantão funcional com navegação para cada paciente.




Dia 10: Fluxo Completo da Passagem de Plantão (Integração)

O décimo dia conecta todas as peças da Sprint 2 em um fluxo funcional de ponta a ponta.

Tarefas específicas:

1.
Implementar o fluxo completo:

•
Médico abre o app → tela "Iniciar Plantão".

•
Toca em "Fotografar Planilha de Passagem".

•
Tira a foto → loading "Extraindo leitos..." (~5 segundos).

•
Tela de seleção de leitos aparece com os dados extraídos.

•
Médico seleciona seus leitos → "Confirmar".

•
Dashboard do plantão aparece com os cards dos pacientes.



2.
Tratar edge cases:

•
Planilha com mais de uma página (o médico pode tirar múltiplas fotos).

•
Planilha com dados parciais (campos null são exibidos como "—").

•
Erro na extração (botão "Tentar novamente" ou "Preencher manualmente").

•
Opção "Pular Passagem" para médicos que preferem adicionar leitos manualmente.



3.
Implementar a adição manual de leitos:

•
Botão "+" no dashboard para adicionar um leito manualmente.

•
Formulário simples: número do leito (obrigatório), nome (opcional).



4.
Testar o fluxo completo com as imagens reais.

Entrega da Sprint 2: Fluxo de passagem de plantão funcional. O médico fotografa a planilha, seleciona seus leitos e tem o dashboard pronto. Este é o primeiro "momento de mágica" do produto.




Sprint 3 — Motor de IA (Dias 11 a 15)

A terceira sprint implementa a extração de sinais vitais e exames laboratoriais — o coração técnico do produto.

Dia 11: Extração de Sinais Vitais e Labs

Tarefas específicas:

1.
Adicionar os prompts de extração na Edge Function:

Prompt para Sinais Vitais:


"Analise esta foto de uma tabela de sinais vitais de um hospital brasileiro. Extraia TODOS os sinais vitais visíveis. Para cada sinal (FC, FR, PAS, PAD, T, SAT, DX), calcule o valor MÍNIMO e MÁXIMO. Para DX (Dextro/Glicemia), liste TODOS os valores individuais com seus respectivos horários. Retorne APENAS JSON válido."

Prompt para Labs:


"Analise esta foto de resultados de exames laboratoriais de um hospital brasileiro. Extraia TODOS os exames visíveis com nome, resultado numérico e unidade. Ignore VCM, HCM, CHCM e RDW a menos que explicitamente solicitado. Retorne APENAS JSON válido."



2.
Definir as interfaces TypeScript (VitalsExtraction, LabExtraction) conforme o PRD.

3.
Integrar na PatientPage.tsx:

•
Dentro de cada leito, o médico toca em "Fotografar Controles" ou "Fotografar Labs".

•
A câmera abre com o tipo pré-selecionado.

•
Após a foto, o app processa e exibe os dados extraídos.



4.
Testar com as 3 fontes de dados reais (Vitais PDF, WinhospWeb, Shift).

Entrega do Dia 11: Extração de vitais e labs funcional dentro do contexto de cada leito.




Dia 12: Validação, Sanitização e Formatação

Tarefas específicas:

1.
Criar src/utils/validators.ts com os ranges fisiológicos do PRD:

Sinal
Range Aceito
Descarte
FC
10-200 bpm
< 10 ou > 200
SAT
50-100%
< 30 ou > 100 (30-50 adiciona "?")
FR
4-60 irpm
< 4 ou > 60
PAS
40-300 mmHg
< 40 ou > 300
PAD
20-200 mmHg
< 20 ou > 200
T
30-43 °C
< 30 ou > 43
DX
10-600 mg/dL
< 10 ou > 600




1.
Criar src/utils/formatter.ts com:

•
Formatação de vitais com regras especiais de DX (horário para < 80 ou > 300) e Temperatura (horário para febre > 37,7 ou hipotermia < 35,0).

•
Formatação de labs com hierarquia de ordenação (Série Vermelha → Leucograma → Plaquetas → Renal → Eletrólitos → Hepática → Outros) e abreviações médicas.



2.
Criar testes unitários com Vitest para validators e formatters.

3.
Exibir os dados formatados na PatientPage.tsx com preview visual.

Entrega do Dia 12: Camada de validação e formatação completa com testes passando.




Dia 13: Checklist Clínico Expandido (12 Campos)

O décimo terceiro dia implementa o formulário de checklist com todos os 12 campos definidos no PRD v2.0.

Tarefas específicas:

1.
Criar src/components/Checklist.tsx com as seguintes seções (accordion colapsável):

#
Seção
Input
Condicional
1
Leito
Auto-preenchido
—
2
Acompanhante
Toggle
—
3
Hemodinâmica
Radio (3 opções)
Se DVA → checkboxes de quais
4
Ventilação
Radio (7 opções)
Se Cateter → L/min. Se IOT → Modo, FiO2, PEEP, FR
5
Diurese
Radio (5 opções)
Se SVD/Cistostomia → Volume 24h
6
Evacuação
Radio (4 opções)
Se Ausente → dias. Opção Colostomia
7
Mobilidade
Radio (3 opções)
—
8
Queixa Álgica
Toggle
Se Sim → Localização + EVA (0-10)
9
Dieta
Radio (5 opções)
Se VO → Aceitação (Boa/Regular/Ruim)
10
Acessos Venosos
Checkboxes
Se Periférico → Local. Se CVC → Local
11
Feridas/Curativos
Toggle
Se Sim → Localização + Aspecto
12
Antibióticos
Lista dinâmica
Auto-preenchido da planilha. Botão +/-




1.
Implementar campos condicionais: só aparecem quando a opção que os ativa é selecionada.

2.
Implementar auto-save no zustand store (dados persistem enquanto o app estiver aberto).

3.
Integrar o checklist na PatientPage.tsx como uma seção expansível.

Entrega do Dia 13: Formulário de checklist funcional e responsivo com todos os 12 campos.




Dia 14: Gerador de Evolução e Exportação

Tarefas específicas:

1.
Criar src/utils/evolutionGenerator.ts que compila checklist + vitais + labs:

Plain Text


LEITO [número] — [X]º DIH

[Bloco do checklist em texto corrido]

CONTROLES (24h):
[Vitais formatados]

LABS ([data]):
[Labs formatados]

EF: [Exame físico ou "[Descrever]"]

P: [Conduta ou "[Conduta]"]





2.
Criar a tela de evolução dentro da PatientPage.tsx:

•
Exibir o texto completo em área formatada (fundo escuro, fonte monospace).

•
Botão principal: "Copiar Evolução" (verde-lima, destaque visual).

•
Botão secundário: "Editar" (permite ajustes manuais antes de copiar).

•
Feedback visual: "Copiado!" com ícone de check por 2 segundos.



3.
Implementar a funcionalidade "Copiar Tudo" no dashboard:

•
Concatena todas as evoluções do plantão em um único texto.

•
Separador entre pacientes: linha em branco + "---".



4.
Implementar o botão "Enviar para Invertexto":

•
Abre a URL configurada pelo médico em nova aba.

•
Copia o texto automaticamente para a área de transferência.

•
Exibe instrução: "O texto foi copiado. Cole (Ctrl+V) no Invertexto."



5.
Implementar opções alternativas: Web Share API (WhatsApp, Telegram) e download como .txt.

Entrega do Dia 14: Texto de evolução completo gerado automaticamente, editável e exportável.




Dia 15: Integração End-to-End e Testes

Tarefas específicas:

1.
Testar o fluxo completo de ponta a ponta:

•
Foto da planilha → Seleção de leitos → Para cada leito: foto dos controles + foto dos labs + checklist → Evolução gerada → Copiar.



2.
Testar edge cases:

•
Foto com reflexo/brilho na tela.

•
Foto parcialmente cortada.

•
Rede lenta (simular com Chrome DevTools throttling).

•
Câmera negada pelo usuário.

•
Leito sem foto de vitais (apenas checklist).

•
Leito sem foto de labs (apenas vitais + checklist).



3.
Otimizar performance:

•
Compressão de imagens antes do envio (reduzir de ~3MB para ~500KB).

•
Lazy loading de componentes pesados.

•
Debounce no auto-save do checklist.



4.
Corrigir bugs encontrados.

Entrega da Sprint 3: Fluxo completo funcional e testado. O produto faz o que promete: planilha → fotos → checklist → evolução → copiar.




Sprint 4 — Polimento e Beta (Dias 16 a 23)

A quarta sprint prepara o produto para os primeiros usuários reais. Foco em LGPD, onboarding, tratamento de erros e distribuição para beta testers.

Dia 16: LGPD e Segurança

Tarefas específicas:

1.
Implementar o aviso de LGPD na tela de login:


"Este aplicativo não armazena dados de pacientes. Todas as informações clínicas são processadas em memória e apagadas ao fechar o aplicativo."



2.
Implementar a limpeza automática de dados:

•
Ao fechar o app (beforeunload), limpar todo o state do zustand.

•
Ao fazer logout, limpar todo o state.

•
Não usar localStorage para dados de pacientes.



3.
Garantir que a chave da API da OpenAI nunca é exposta no frontend (todas as chamadas passam pela Edge Function). Adicionar rate limiting (máximo 50 requests/hora por usuário).

4.
Implementar Termos de Uso e Política de Privacidade com tela de aceite no primeiro login.

Entrega do Dia 16: App em conformidade básica com a LGPD 
.




Dia 17: Onboarding e UX

Tarefas específicas:

1.
Criar o fluxo de onboarding (primeira vez que o médico abre o app):

•
Tela 1: "Bem-vindo ao Plantão HealthLab" + breve descrição.

•
Tela 2: "Fotografe a planilha de passagem" + ilustração.

•
Tela 3: "Tire fotos dos exames e controles" + ilustração.

•
Tela 4: "O texto sai pronto para copiar" + exemplo real.

•
Botão: "Começar" → vai para a câmera de passagem.



2.
Implementar empty states com instruções claras:

•
Dashboard sem pacientes: "Fotografe a planilha de passagem para começar."

•
Leito sem dados: "Tire fotos dos controles e labs deste paciente."



3.
Implementar tratamento de erros amigável:

•
Erro de rede: "Sem conexão. Verifique o Wi-Fi do hospital."

•
Erro da IA: "Não conseguimos ler esta foto. Tente tirar outra com melhor iluminação."

•
Erro de câmera: "Permita o acesso à câmera nas configurações do celular."



4.
Adicionar loading states com mensagens contextuais e animações de progresso.

Entrega do Dia 17: Experiência de primeiro uso polida.




Dia 18: Deploy e Configuração de Produção

Tarefas específicas:

1.
Configurar o deploy na Vercel (ou plataforma escolhida):

•
Conectar o repositório GitHub.

•
Configurar variáveis de ambiente de produção.

•
Configurar o domínio app.healthlab.com.br.

•
Habilitar HTTPS (automático na Vercel).



2.
Configurar o Supabase para produção:

•
Verificar RLS em todas as tabelas.

•
Configurar redirect URLs de produção.

•
Deploy da Edge Function de extração com a OPENAI_API_KEY.



3.
Configurar monitoramento: Sentry (erros) + Umami (analytics).

4.
Testar o PWA em produção (instalar no celular, verificar Service Worker e manifest).

Entrega do Dia 18: App em produção, acessível via app.healthlab.com.br.




Dias 19-20: Testes Beta com Médicos Reais

Tarefas específicas:

1.
Recrutar 5 a 10 médicos plantonistas para o beta teste.

2.
Enviar o link do app + instruções de instalação (PWA).

3.
Criar formulário de feedback:

•
"A planilha de passagem foi extraída corretamente?" (Sim/Não/Parcialmente)

•
"Os controles e labs foram extraídos corretamente?" (Sim/Não/Parcialmente)

•
"O checklist cobre tudo que você precisa?" (Sim/Faltou algo)

•
"Quanto tempo você economizou por paciente?" (estimativa)

•
"Você usaria isso todos os plantões?" (1-10)

•
"Qual sistema hospitalar você usa?" (MV, Tasy, WinhospWeb, Shift, Outro)



4.
Acompanhar o uso em tempo real via analytics.

5.
Estar disponível para suporte via WhatsApp durante os plantões de teste.

Entrega dos Dias 19-20: Feedback real de médicos usando o app em plantões reais.




Dias 21-23: Iteração e Ajustes Finais

Tarefas específicas:

1.
Analisar o feedback dos beta testers.

2.
Corrigir os bugs mais críticos reportados.

3.
Ajustar os prompts da IA (ex: sistema hospitalar que não foi bem reconhecido, planilha com formato inesperado).

4.
Ajustar o checklist se os médicos pedirem campos adicionais ou remoção de campos desnecessários.

5.
Ajustar a formatação de saída conforme preferência dos médicos.

6.
Documentar os aprendizados e planejar a próxima fase (monetização).

Entrega da Sprint 4 e do MVP: Produto funcional, testado por médicos reais, com feedback incorporado.




Pós-MVP: O Que Vem Depois

Após a validação do MVP com os beta testers, as próximas prioridades são:

Prioridade
Feature
Justificativa
P0
Integração Stripe (paywall)
Monetização. Só implementar quando os médicos disserem "não consigo dar plantão sem isso".
P1
Templates multi-profissionais
Enfermagem, Fisioterapia, Nutrição — expande o mercado 4x.
P2
Modo offline (cache local)
Hospitais com Wi-Fi instável. Service Worker + cache de assets.
P3
Histórico de evoluções (opt-in)
Médicos que querem rever evoluções anteriores. Requer consentimento LGPD explícito.
P4
OCR híbrido (on-device + cloud)
ML Kit (local) + fallback OpenAI. Reduz custo de IA em 80%.
P5
Reconhecimento de planilhas manuscritas
Melhorar a extração de passagens de plantão escritas à mão.







Stack Tecnológica Final

Camada
Tecnologia
Custo Mensal
Frontend
React 19 + Vite + Tailwind CSS 4 + PWA
R$ 0 (dev)
Hosting
Vercel Pro
~R$ 114
Auth + DB
Supabase (Free Tier)
R$ 0
Backend (Edge Functions)
Supabase Edge Functions
R$ 0 (incluso)
IA/OCR
OpenAI GPT-4o-mini ou GPT-4.1 Nano
~R$ 4/médico/mês
Pagamentos
Stripe (pós-MVP)
3,99% + R$ 0,50/tx
Monitoramento
Sentry Free + Umami
R$ 0
Total (100 médicos)


~R$ 521/mês




Nota: O custo de IA subiu de R$ 2 para R$ 4/médico/mês devido à foto adicional da planilha de passagem.




Checklist de Entrega por Sprint

Sprint 1 — Fundação




Projeto React + Vite + TypeScript configurado




PWA instalável (manifest + service worker)




Supabase configurado (auth + tabelas)




Login/cadastro funcional




Layout com navegação por abas




Identidade visual HealthLab aplicada

Sprint 2 — Passagem de Plantão




Câmera funcional no PWA com seleção de tipo




Extração de planilha de passagem via OpenAI




Tela de seleção de leitos




Dashboard do plantão com cards por leito




Navegação Dashboard → Paciente → Câmera




Adição manual de leitos (fallback)

Sprint 3 — Motor de IA




Extração de sinais vitais funcional




Extração de labs funcional




Validação/sanitização de dados (ranges fisiológicos)




Formatação de saída conforme PRD




Checklist clínico expandido (12 campos)




Gerador de texto de evolução




Exportação (copiar, Invertexto, compartilhar)




Fluxo end-to-end funcional

Sprint 4 — Polimento e Beta




Conformidade LGPD básica




Onboarding de primeiro uso




Tratamento de erros amigável




Deploy em produção




Beta teste com 5-10 médicos




