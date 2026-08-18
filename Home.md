<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Danielle Silva — Psicanalista clínica, mentora de carreira e estrategista de negócios. Inteligência relacional para transformar carreiras, organizações e negócios.">
    <title>Danielle Silva | Psicanalista · Mentora · Estrategista</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;0,700;1,400&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --azul-1: #0f1c3f;
            --azul-2: #1a2744;
            --azul-3: #162447;
            --azul-4: #1e3a5f;
            --bege-1: #f5f0e8;
            --bege-2: #ede4d3;
            --bege-3: #e8ddd0;
            --bege-4: #d4c4b0;
            --transicao: all 0.4s cubic-bezier(0.165, 0.84, 0.44, 1);
        }
        * { margin: 0; padding: 0; box-sizing: border-box; }
        html { scroll-behavior: smooth; }
        body { font-family: 'Inter', sans-serif; background-color: var(--bege-1); color: var(--azul-2); line-height: 1.7; overflow-x: hidden; }
        h1, h2, h3, h4, .logo-font { font-family: 'Cormorant Garamond', serif; font-weight: 600; }
        section { padding: 100px 10%; position: relative; }
        .container { max-width: 1200px; margin: 0 auto; }
        nav { background-color: var(--azul-2); padding: 15px 10%; position: fixed; width: 100%; top: 0; z-index: 1000; display: flex; justify-content: space-between; align-items: center; box-shadow: 0 4px 20px rgba(0,0,0,0.15); }
        .logo-container { color: var(--bege-1); text-decoration: none; }
        .logo-font { font-size: 1.6rem; display: block; line-height: 1; }
        .sublogo { font-size: 0.75rem; font-family: 'Inter', sans-serif; font-weight: 300; opacity: 0.8; letter-spacing: 1px; }
        .nav-links { display: flex; gap: 25px; align-items: center; }
        .nav-links a { color: var(--bege-1); text-decoration: none; font-size: 0.85rem; font-weight: 400; transition: var(--transicao); }
        .nav-links a:hover { color: var(--bege-4); }
        .menu-toggle { display: none; color: var(--bege-1); font-size: 1.5rem; cursor: pointer; }
        .btn { display: inline-block; padding: 14px 30px; text-decoration: none; border-radius: 2px; font-weight: 600; font-size: 0.8rem; text-transform: uppercase; letter-spacing: 1.5px; transition: var(--transicao); cursor: pointer; border: 1px solid transparent; }
        .btn-bege { background-color: var(--bege-3); color: var(--azul-1); }
        .btn-bege:hover { background-color: var(--bege-4); transform: translateY(-2px); }
        .btn-azul { background-color: var(--azul-1); color: var(--bege-1); }
        .btn-azul:hover { background-color: var(--azul-4); transform: translateY(-2px); }
        .btn-outline-bege { border-color: var(--bege-3); color: var(--bege-3); }
        .btn-outline-bege:hover { background-color: var(--bege-3); color: var(--azul-1); }
        .hero { background-color: var(--azul-1); color: var(--bege-1); min-height: 100vh; display: flex; flex-direction: column; justify-content: center; padding-top: 120px; }
        .tagline { font-size: 0.9rem; text-transform: uppercase; letter-spacing: 4px; margin-bottom: 25px; color: var(--bege-4); }
        .hero h1 { font-size: 3.8rem; line-height: 1.1; max-width: 900px; margin-bottom: 30px; }
        .hero p { font-size: 1.2rem; max-width: 700px; margin-bottom: 45px; font-weight: 300; opacity: 0.9; }
        .hero-btns { display: flex; gap: 20px; flex-wrap: wrap; }
        .tag-small { display: inline-block; font-size: 0.7rem; text-transform: uppercase; letter-spacing: 2px; margin-bottom: 15px; padding: 4px 12px; border: 1px solid currentColor; border-radius: 20px; }
        .info-box { background: rgba(255,255,255,0.03); padding: 25px; border-left: 3px solid var(--bege-4); margin-bottom: 20px; height: 100%; }
        .info-box h4 { font-family: 'Inter', sans-serif; font-size: 0.9rem; text-transform: uppercase; margin-bottom: 10px; color: var(--bege-4); }
        .grid-3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 30px; }
        .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 60px; align-items: center; }
        .como-atuo-card { background: white; padding: 40px; box-shadow: 0 10px 30px rgba(0,0,0,0.05); transition: var(--transicao); border-top: 5px solid var(--azul-1); }
        .como-atuo-card:hover { transform: translateY(-10px); }
        .como-atuo-card.acento-bege { border-top-color: var(--bege-4); }
        .como-atuo-card.acento-azul-medio { border-top-color: var(--azul-4); }
        .frente-img { width: 100%; border-radius: 4px; box-shadow: 20px 20px 0 var(--bege-3); }
        .storyboard-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 25px; margin-top: 40px; }
        .story-block { background: white; padding: 30px; border-radius: 4px; border: 1px solid var(--bege-3); }
        .story-step { margin-bottom: 15px; font-size: 0.9rem; }
        .story-step strong { color: var(--azul-1); display: block; margin-bottom: 4px; }
        .diagrama-container { text-align: center; padding: 40px; background: rgba(255,255,255,0.05); border: 1px dashed var(--bege-4); margin: 40px 0; }
        .diagrama-text { font-family: 'Cormorant Garamond', serif; font-size: 1.5rem; letter-spacing: 2px; }
        .artigo-card { padding: 30px; border: 1px solid rgba(255,255,255,0.1); transition: var(--transicao); cursor: pointer; }
        .artigo-card:hover { background: var(--bege-1); color: var(--azul-1); }
        footer { background-color: var(--azul-1); color: var(--bege-1); padding: 80px 10% 40px; text-align: center; }
        .social-links { display: flex; justify-content: center; gap: 30px; margin: 30px 0; }
        .social-links a { color: var(--bege-1); font-size: 1.4rem; transition: var(--transicao); }
        .social-links a:hover { color: var(--bege-4); }
        @media (max-width: 1024px) { .grid-3, .grid-2, .storyboard-grid { grid-template-columns: 1fr; } .hero h1 { font-size: 2.8rem; } section { padding: 80px 5%; } .nav-links { display: none; } .menu-toggle { display: block; } .nav-links.active { display: flex; flex-direction: column; position: absolute; top: 70px; left: 0; width: 100%; background: var(--azul-2); padding: 40px; box-shadow: 0 10px 20px rgba(0,0,0,0.2); } }
    </style>
</head>
<body>
    <nav>
        <a href="#" class="logo-container">
            <span class="logo-font">Danielle Silva</span>
            <span class="sublogo">Psicanalista · Mentora · Estrategista</span>
        </a>
        <div class="nav-links" id="navLinks">
            <a href="#individual">Atendimento Individual</a>
            <a href="#organizacoes">Organizações</a>
            <a href="#impulsiona">Impulsiona Negócios</a>
            <a href="#sobre">Sobre</a>
            <a href="#insights">Insights</a>
            <a href="#contato" class="btn btn-bege" style="padding: 10px 20px;">Contato</a>
        </div>
        <i class="fas fa-bars menu-toggle" onclick="toggleMenu()"></i>
    </nav>

    <section class="hero">
        <div class="container">
            <p class="tagline">Inteligência relacional que transforma carreiras, organizações e negócios.</p>
            <h1>O mesmo padrão que se repete nos seus relacionamentos aparece na sua liderança.</h1>
            <p>Psicanálise, mentoria de carreira, educação corporativa e método de posicionamento digital — três frentes integradas para quem quer parar de repetir o que não funciona.</p>
            <div class="hero-btns">
                <a href="#individual" class="btn btn-bege">Atendimento individual</a>
                <a href="#organizacoes" class="btn btn-outline-bege">Para organizações</a>
                <a href="#impulsiona" class="btn btn-outline-bege">Impulsiona Negócios</a>
            </div>
        </div>
    </section>

    <section id="atuo">
        <div class="container">
            <div style="text-align: center; margin-bottom: 60px;">
                <h2 style="font-size: 3rem;">Três frentes, uma escuta.</h2>
                <p style="max-width: 700px; margin: 20px auto;">Cada frente tem seu público, sua dor e sua metodologia — mas todas nascem do mesmo lugar: a compreensão de que padrões relacionais determinam resultados.</p>
            </div>
            <div class="grid-3">
                <div class="como-atuo-card">
                    <h3 style="font-size: 1.8rem; margin-bottom: 15px;">Atendimento Individualizado</h3>
                    <p style="font-size: 0.95rem; margin-bottom: 25px;">Clínica psicanalítica e mentoria de carreira para profissionais e líderes que sentem que os mesmos conflitos se repetem em roupagens diferentes.</p>
                    <a href="#individual" class="btn btn-azul">Conhecer</a>
                </div>
                <div class="como-atuo-card acento-bege">
                    <h3 style="font-size: 1.8rem; margin-bottom: 15px;">Para Organizações</h3>
                    <p style="font-size: 0.95rem; margin-bottom: 25px;">Palestras, intervenções e treinamentos em inteligência relacional, NR-1 e saúde emocional no trabalho via Pope Educação Corporativa.</p>
                    <a href="#organizacoes" class="btn btn-azul">Conhecer</a>
                </div>
                <div class="como-atuo-card acento-azul-medio">
                    <h3 style="font-size: 1.8rem; margin-bottom: 15px;">Impulsiona Negócios</h3>
                    <p style="font-size: 0.95rem; margin-bottom: 25px;">Método estruturado para transformar seu LinkedIn em uma máquina de atração com narrativa, storyboard e ICP mapeado.</p>
                    <a href="#impulsiona" class="btn btn-azul">Conhecer</a>
                </div>
            </div>
        </div>
    </section>

    <section id="individual" style="background-color: var(--azul-3); color: var(--bege-1);">
        <div class="container">
            <span class="tag-small">Frente 1 · Atendimento Individual</span>
            <h2 style="font-size: 3rem; margin-bottom: 50px;">A escuta que muda o padrão que se repete em você.</h2>
            <div class="grid-2">
                <div>
                    <p style="font-size: 1.2rem; font-style: italic; margin-bottom: 30px;">"Você já percebeu que certas histórias se repetem — em roupagens diferentes, mas com o mesmo final? Não é falta de inteligência. É um padrão inconsciente que precisa ser escutado, não silenciado."</p>
                    <div class="grid-2" style="gap: 20px;">
                        <div class="info-box">
                            <h4>Para quem é</h4>
                            <p style="font-size: 0.85rem;">Profissionais e líderes com padrões repetitivos, ansiedade, conflitos amorosos ou transições difíceis.</p>
                        </div>
                        <div class="info-box">
                            <h4>Dores</h4>
                            <ul style="font-size: 0.85rem; list-style: none;">
                                <li>• Repetição de relações</li>
                                <li>• Dificuldade de intimidade</li>
                                <li>• Ansiedade paralisante</li>
                            </ul>
                        </div>
                    </div>
                    <div class="info-box" style="margin-top: 20px;">
                        <h4>Metodologia & Resultado</h4>
                        <p style="font-size: 0.85rem;">A psicanálise resolve fundo. O resultado é clareza sobre padrões e decisões mais conscientes.</p>
                    </div>
                    <a href="https://wa.me/5519982666161?text=Ol%C3%A1%2C%20tenho%20interesse%20na%20consulta%20com%20a%20psicanalista%20cl%C3%ADnica%20Danielle%20Silva" class="btn btn-bege" style="margin-top: 30px;"><i class="fab fa-whatsapp"></i> Conversar no WhatsApp</a>
                    <p style="margin-top: 20px; font-size: 0.75rem; opacity: 0.7;">Atendimento online, todo o Brasil</p>
                </div>
                <div>
                    <img src="foto-perfil.jpg" alt="Danielle Silva" class="frente-img">
                </div>
            </div>
        </div>
    </section>

    <section style="background-color: var(--bege-2);">
        <div class="container">
            <span class="tag-small">Frente 1 · Atendimento Individual</span>
            <h2 style="font-size: 3rem; margin-bottom: 40px; max-width: 800px;">Transição de carreira não é sobre o que você faz. É sobre o que se repete nas suas escolhas.</h2>
            <div class="grid-3">
                <div class="info-box" style="border-color: var(--azul-1);">
                    <h4>O Cenário</h4>
                    <p style="font-size: 0.9rem;">"Você fez tudo certo — e mesmo assim sente que falta algo. Chegou onde queria e não sabe por que não está satisfeito."</p>
                </div>
                <div class="info-box" style="border-color: var(--azul-1);">
                    <h4>Metodologia</h4>
                    <p style="font-size: 0.9rem;">Mentoria estratégica que alinha desejo pessoal e ambição corporativa com escuta psicanalítica.</p>
                </div>
                <div class="info-box" style="border-color: var(--azul-1);">
                    <h4>Resultado</h4>
                    <p style="font-size: 0.9rem;">Líderes que saem de crises de identidade para decisões com clareza e presença consciente.</p>
                </div>
            </div>
            <div style="text-align: center; margin-top: 50px;">
                <a href="https://calendly.com/vida-sucesso/sessao-diagnostica" class="btn btn-azul">Quero conversar sobre minha transição</a>
            </div>
        </div>
    </section>

    <section id="organizacoes" style="background-color: var(--azul-2); color: var(--bege-1);">
        <div class="container">
            <span class="tag-small">Frente 2 · Para Organizações</span>
            <h2 style="font-size: 3rem; margin-bottom: 30px;">Inteligência relacional como vantagem competitiva.</h2>
            <p style="font-size: 1.2rem; margin-bottom: 50px; opacity: 0.9;">"O burnout não começa numa tarefa. Começa numa relação."</p>
            <div class="grid-3" style="margin-bottom: 50px;">
                <div class="como-atuo-card" style="color: var(--azul-1);">
                    <i class="fas fa-users-rectangle" style="font-size: 2rem; margin-bottom: 20px;"></i>
                    <h4>Palestras Corporativas</h4>
                    <p style="font-size: 0.85rem;">CNV, gestão de conflitos e relacionamentos interpessoais.</p>
                </div>
                <div class="como-atuo-card" style="color: var(--azul-1);">
                    <i class="fas fa-shield-heart" style="font-size: 2rem; margin-bottom: 20px;"></i>
                    <h4>Implementação NR-1</h4>
                    <p style="font-size: 0.85rem;">Mapeamento de riscos psicossociais e apoio a líderes.</p>
                </div>
                <div class="como-atuo-card" style="color: var(--azul-1);">
                    <i class="fas fa-brain" style="font-size: 2rem; margin-bottom: 20px;"></i>
                    <h4>Treinamentos</h4>
                    <p style="font-size: 0.85rem;">Workshops práticos com metodologia psicanalítica aplicada.</p>
                </div>
            </div>
            <div class="grid-2">
                <div class="info-box">
                    <h4>Diferencial</h4>
                    <p>Não é palestra motivacional — é intervenção psicanalítica aplicada ao contexto corporativo para humanizar a gestão.</p>
                </div>
                <div class="info-box">
                    <h4>Resultado</h4>
                    <p>Equipes com menos conflitos crônicos, líderes com presença e indicadores de NR-1 implementados.</p>
                </div>
            </div>
            <div style="text-align: center; margin-top: 60px;">
                <a href="https://calendly.com/vida-sucesso/sessao-diagnostica" class="btn btn-bege">Solicitar diagnóstico organizacional</a>
            </div>
        </div>
    </section>

    <section id="impulsiona">
        <div class="container">
            <span class="tag-small">Frente 3 · Método de Posicionamento</span>
            <h2 style="font-size: 3rem; margin-bottom: 30px;">Transforme seu LinkedIn numa máquina de atração.</h2>
            <p style="max-width: 700px; margin-bottom: 50px;">"Conteúdo sem narrativa é ruído. Narrativa sem método é sorte. Método sem ICP é desperdício."</p>
            <div class="storyboard-grid">
                <div class="story-block">
                    <h4 style="margin-bottom: 20px; color: var(--azul-4);">Consultores & Especialistas</h4>
                    <div class="story-step"><strong>1. Reconhecimento</strong> Você é referência, mas ninguém fora da sua bolha sabe.</div>
                    <div class="story-step"><strong>2. Tensão</strong> Seu concorrente com menos saber está fechando clientes.</div>
                    <div class="story-step"><strong>3. Método</strong> Narrativa onde cada post responde a uma dor específica.</div>
                    <div class="story-step"><strong>4. Transformação</strong> De invisível para autoridade com funil de atração.</div>
                </div>
                <div class="story-block">
                    <h4 style="margin-bottom: 20px; color: var(--azul-4);">Empreendedores</h4>
                    <div class="story-step"><strong>1. Reconhecimento</strong> Seu produto é excelente, mas seu perfil é genérico.</div>
                    <div class="story-step"><strong>2. Tensão</strong> Você não tem tempo para postar 'inspirações' vazias.</div>
                    <div class="story-step"><strong>3. Método</strong> Storyboard alinhado à jornada: dor → solução → prova.</div>
                    <div class="story-step"><strong>4. Transformação</strong> LinkedIn como canal real de aquisição de clientes.</div>
                </div>
                <div class="story-block">
                    <h4 style="margin-bottom: 20px; color: var(--azul-4);">Líderes Corporativos</h4>
                    <div class="story-step"><strong>1. Reconhecimento</strong> Você lidera projetos, mas sua rede não vê autoridade.</div>
                    <div class="story-step"><strong>2. Tensão</strong> Silêncio no LinkedIn é ausência de narrativa de liderança.</div>
                    <div class="story-step"><strong>3. Método</strong> Posicionamento de Thought Leadership e ensaios de valor.</div>
                    <div class="story-step"><strong>4. Transformação</strong> De executivo discreto para voz de referência no setor.</div>
                </div>
            </div>
            <div style="text-align: center; margin-top: 60px;">
                <a href="https://calendly.com/vida-sucesso/sessao-diagnostica" class="btn btn-azul">Quero aplicar o método no meu LinkedIn</a>
            </div>
        </div>
    </section>

    <section style="background-color: var(--azul-1); color: var(--bege-1);">
        <div class="container" style="text-align: center;">
            <h2 style="font-size: 2.5rem; margin-bottom: 20px;">Como as frentes se conectam</h2>
            <p style="opacity: 0.8; margin-bottom: 40px;">O visitante pode entrar por qualquer frente — e descobrir que todas conversam entre si.</p>
            <div class="diagrama-container">
                <div class="diagrama-text">
                    Clínico & Psicanálise <i class="fas fa-arrow-right"></i> Mentoria de Carreira <i class="fas fa-arrow-right"></i> Impulsiona Negócios
                </div>
                <div style="font-size: 2rem; margin: 10px 0;">
                    <i class="fas fa-arrow-up"></i> <span style="display:inline-block; width: 300px; border-bottom: 1px dashed var(--bege-4); vertical-align: middle;"></span> <i class="fas fa-arrow-down"></i>
                </div>
                <div class="diagrama-text">Organizações</div>
            </div>
            <div class="grid-2" style="text-align: left; font-size: 0.9rem; gap: 30px;">
                <ul style="list-style: none;">
                    <li style="margin-bottom: 15px;"><i class="fas fa-check" style="color: var(--bege-4); margin-right: 10px;"></i> Chega pela Clínica → descobre padrão na carreira → vai para Mentoria.</li>
                    <li><i class="fas fa-check" style="color: var(--bege-4); margin-right: 10px;"></i> Na Mentoria → percebe que precisa de posicionamento → vai para Impulsiona.</li>
                </ul>
                <ul style="list-style: none;">
                    <li style="margin-bottom: 15px;"><i class="fas fa-check" style="color: var(--bege-4); margin-right: 10px;"></i> Líder em Impulsiona → vê conflitos na equipe → contrata Organizações.</li>
                    <li><i class="fas fa-check" style="color: var(--bege-4); margin-right: 10px;"></i> Empresa em Organizações → indica Atendimento Individual para executivos.</li>
                </ul>
            </div>
        </div>
    </section>

    <section id="sobre" style="background-color: var(--bege-2);">
        <div class="container">
            <div class="grid-2">
                <div>
                    <img src="foto-perfil.jpg" alt="Danielle Silva" class="frente-img" style="max-width: 400px; aspect-ratio: 4/5; object-fit: cover;">
                </div>
                <div>
                    <h2 style="font-size: 3rem; margin-bottom: 30px;">Sobre</h2>
                    <p style="margin-bottom: 20px;">Minha trajetória une a clareza estratégica do mundo corporativo à escuta acolhedora da psicanálise. Acredito que a maturidade profissional é fruto do autoconhecimento — e que consultório e mentoria são espaços dedicados a decodificar o que trava a sua evolução.</p>
                    <p style="margin-bottom: 20px;">Durante mais de 23 anos, atuei no ecossistema corporativo acompanhando profissionais brilhantes ocuparem posições estratégicas e, ainda assim, enfrentarem um teto invisível: relações frágeis, conflitos não resolvidos e um desalinhamento silencioso entre quem são, o que comunicam e como lideram.</p>
                    <p style="margin-bottom: 20px;">Integro mais de duas décadas de prática corporativa — como executiva na indústria farmacêutica, Top Voice em posicionamento e professora de MBA na FGV — à profundidade da psicanálise, investigando as dinâmicas emocionais e inconscientes por trás da tomada de decisão, da autossabotagem, da síndrome do impostor e do burnout.</p>
                    <p style="margin-bottom: 20px;">Sou psicanalista clínica com formação pelo IBCP (Instituto Brasileiro de Clínica Psicanalítica) e mentora de carreira, atendendo online para todo o Brasil.</p>
                    <p style="margin-top: 30px; font-weight: 600;">Atendimento online, todo o Brasil</p>
                </div>
            </div>
        </div>
    </section>

    <section id="insights" style="background-color: var(--azul-3); color: var(--bege-1);">
        <div class="container">
            <h2 style="font-size: 3rem; margin-bottom: 10px;">Insights</h2>
            <p style="margin-bottom: 50px; opacity: 0.8;">Escritos recentes.</p>
            <div class="grid-2" style="gap: 20px;">
                <div class="artigo-card"><h4>Por que repetimos o mesmo tipo de parceiro</h4><small>Blog</small></div>
                <div class="artigo-card"><h4>O burnout que começa numa relação, não numa tarefa</h4><small>Blog</small></div>
                <div class="artigo-card"><h4>Ciúme: sintoma ou linguagem?</h4><small>Artigo convidado</small></div>
                <div class="artigo-card"><h4>Autoridade e culpa: o nó dos líderes de primeira viagem</h4><small>Blog</small></div>
            </div>
        </div>
    </section>

    <section id="contato" style="background-color: var(--bege-2); text-align: center;">
        <div class="container">
            <h2 style="font-size: 3.5rem; margin-bottom: 20px;">Qual frente conversa com seu momento?</h2>
            <p style="margin-bottom: 50px; max-width: 700px; margin-left: auto; margin-right: auto;">Sessões semanais online com horário fixo. Palestras e treinamentos sob demanda. Mentoria de posicionamento individual ou em grupo.</p>
            <div class="hero-btns" style="justify-content: center;">
                <a href="https://wa.me/5519982666161?text=Ol%C3%A1%2C%20tenho%20interesse%20na%20consulta%20com%20a%20psicanalista%20cl%C3%ADnica%20Danielle%20Silva" class="btn btn-azul"><i class="fab fa-whatsapp"></i> Conversar no WhatsApp</a>
                <a href="https://calendly.com/vida-sucesso/sessao-diagnostica" class="btn btn-azul">Solicitar diagnóstico organizacional</a>
                <a href="https://calendly.com/vida-sucesso/sessao-diagnostica" class="btn btn-azul">Aplicar método no LinkedIn</a>
            </div>
        </div>
    </section>

    <footer>
        <div class="container">
            <h3 class="logo-font" style="font-size: 2rem;">Danielle Silva</h3>
            <p style="font-size: 0.9rem; opacity: 0.8; margin-top: 10px;">Inteligência relacional que transforma carreiras, organizações e negócios.</p>
            <p style="margin-top: 20px; font-size: 0.8rem;">danielle@impulsionavc.com.br</p>
            <div class="social-links">
                <a href="#"><i class="fab fa-instagram"></i></a>
                <a href="#"><i class="fab fa-linkedin"></i></a>
                <a href="mailto:danielle@impulsionavc.com.br"><i class="fas fa-envelope"></i></a>
            </div>
            <p style="font-size: 0.7rem; opacity: 0.5; border-top: 1px solid rgba(255,255,255,0.1); padding-top: 30px;">© 2026 Danielle Silva. Todos os direitos reservados.</p>
        </div>
    </footer>

    <script>
        function toggleMenu() { document.getElementById('navLinks').classList.toggle('active'); }
        document.querySelectorAll('.nav-links a').forEach(link => { link.addEventListener('click', () => { document.getElementById('navLinks').classList.remove('active'); }); });
        document.querySelectorAll('a[href^="#"]').forEach(anchor => { anchor.addEventListener('click', function (e) { e.preventDefault(); document.querySelector(this.getAttribute('href')).scrollIntoView({ behavior: 'smooth' }); }); });
    </script>
</body>
</html>![alt](url)