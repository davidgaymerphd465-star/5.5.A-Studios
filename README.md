<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>5.5.A STUDIOS | Holding Audiovisual</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;700;900&display=swap');

        :root {
            --55a-blue: #0084ff;
            --55a-dark: #030303;
            --55a-metal: #1a1a1a;
        }

        html { scroll-behavior: smooth; }

        body {
            background-color: var(--55a-dark);
            color: white;
            font-family: 'Inter', sans-serif;
            overflow-x: hidden;
        }

        .hero-gradient {
            background: radial-gradient(circle at center, rgba(0, 132, 255, 0.12) 0%, rgba(0, 0, 0, 0) 70%);
        }

        .glass-card {
            background: rgba(255, 255, 255, 0.02);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.05);
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        .glass-card:hover {
            border-color: var(--55a-blue);
            transform: translateY(-8px);
            box-shadow: 0 15px 40px rgba(0, 132, 255, 0.15);
            background: rgba(255, 255, 255, 0.04);
        }

        .metallic-text {
            background: linear-gradient(180deg, #ffffff 30%, #777777 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            font-weight: 900;
        }

        .glow-blue {
            text-shadow: 0 0 25px rgba(0, 132, 255, 0.4);
        }

        .vignette-overlay {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: radial-gradient(circle, transparent 30%, black 150%);
            pointer-events: none;
            z-index: 50;
        }

        .nav-blur {
            background: rgba(0, 0, 0, 0.7);
            backdrop-filter: blur(20px);
        }

        .btn-primary {
            background: var(--55a-blue);
            box-shadow: 0 0 20px rgba(0, 132, 255, 0.3);
            transition: all 0.3s ease;
        }

        .btn-primary:hover {
            transform: scale(1.05);
            box-shadow: 0 0 35px rgba(0, 132, 255, 0.5);
        }
    </style>
</head>
<body>
    <div class="vignette-overlay"></div>

    <!-- Navegação -->
    <nav class="fixed w-full z-50 px-8 py-5 flex justify-between items-center nav-blur border-b border-white/5">
        <div class="flex items-center gap-2">
            <a href="#" class="text-2xl font-black tracking-tighter metallic-text">5.5.A</a>
        </div>
        <div class="hidden md:flex gap-10 text-xs uppercase tracking-[0.2em] font-medium">
            <a href="#" class="hover:text-blue-500 transition">Início</a>
            <a href="#holding" class="hover:text-blue-500 transition">Holding</a>
            <a href="#david" class="hover:text-blue-500 transition">O Fundador</a>
            <a href="#contato" class="hover:text-blue-500 transition">Contacto</a>
        </div>
        <div class="flex gap-5">
            <a href="https://www.youtube.com/@5.5.AOfficial" target="_blank" class="hover:text-blue-500 transition"><i class="fab fa-youtube text-lg"></i></a>
            <a href="https://www.instagram.com/david.alves_oficial_/" target="_blank" class="hover:text-blue-400 transition"><i class="fab fa-instagram text-lg"></i></a>
        </div>
    </nav>

    <!-- Hero -->
    <section class="relative min-h-screen flex flex-col justify-center items-center text-center px-6 hero-gradient">
        <div class="mb-8">
            <span class="px-5 py-2 border border-blue-500/30 rounded-full text-blue-400 text-[10px] tracking-[0.4em] uppercase font-bold bg-blue-500/5">
                Liderança Audiovisual Independente
            </span>
        </div>
        <h1 class="text-7xl md:text-9xl metallic-text mb-6 glow-blue tracking-tighter">5.5.A STUDIOS</h1>
        <p class="text-gray-400 max-w-3xl text-lg md:text-xl font-light tracking-wide leading-relaxed">
            Uma holding criativa moldada pelo rigor técnico e pela excelência do Absolute Cinema. 
            Elevando o padrão de produção através de múltiplos braços de entretenimento.
        </p>
        <div class="mt-14 flex flex-col sm:flex-row gap-8">
            <a href="https://www.youtube.com/watch?v=vmMYKnB3zVM" target="_blank" class="btn-primary px-10 py-4 rounded-sm font-bold tracking-tighter uppercase text-sm">
                VER FILME SHOW (200K VIEWS)
            </a>
            <a href="#holding" class="px-10 py-4 border border-white/10 hover:bg-white/5 rounded-sm font-bold tracking-tighter uppercase text-sm transition">
                CONHECER A HOLDING
            </a>
        </div>
    </section>

    <!-- David Alves Section -->
    <section id="david" class="py-32 px-6 bg-white/[0.01]">
        <div class="max-w-6xl mx-auto flex flex-col md:flex-row items-center gap-20">
            <div class="flex-1">
                <div class="inline-block p-1 bg-gradient-to-b from-blue-500 to-transparent rounded-lg">
                    <div class="bg-black p-8 rounded-lg border border-white/5">
                        <i class="fas fa-user-tie text-4xl text-blue-500 mb-6"></i>
                        <h2 class="text-4xl font-black mb-4 metallic-text">DAVID ALVES</h2>
                        <div class="flex gap-4 mb-6">
                            <span class="text-blue-400 font-bold text-sm">16 ANOS</span>
                            <span class="text-gray-600">|</span>
                            <span class="text-blue-400 font-bold text-sm">CEO & FUNDADOR</span>
                        </div>
                        <p class="text-gray-400 leading-relaxed text-lg mb-6 italic">
                            "A idade é apenas um detalhe quando a visão é absoluta."
                        </p>
                        <p class="text-gray-500 text-sm leading-relaxed mb-8">
                            David Alves Miranda consolidou-se como uma das mentes mais precoces do audiovisual brasileiro. Com foco em gestão de estúdios e direção criativa, ele coordena a expansão da 5.5.A para novos horizontes tecnológicos.
                        </p>
                        <a href="https://www.instagram.com/david.alves_oficial_/" target="_blank" class="inline-flex items-center gap-3 text-white font-bold hover:text-blue-400 transition">
                            SIGA OS BASTIDORES <i class="fas fa-arrow-right text-xs"></i>
                        </a>
                    </div>
                </div>
            </div>
            <div class="flex-1">
                <h3 class="text-2xl font-bold mb-8 flex items-center gap-3">
                    <span class="w-8 h-1 bg-blue-500"></span> MARCOS DE CARREIRA
                </h3>
                <div class="space-y-8">
                    <div class="flex gap-6">
                        <div class="text-blue-500 font-black text-2xl">200K</div>
                        <div>
                            <h4 class="font-bold text-white">RECONHECIMENTO VIRAL</h4>
                            <p class="text-gray-500 text-sm">Alcançou a marca de 200 mil visualizações no episódio de análise "Guerreiras do K-pop".</p>
                        </div>
                    </div>
                    <div class="flex gap-6">
                        <div class="text-blue-500 font-black text-2xl">1.0K</div>
                        <div>
                            <h4 class="font-bold text-white">COMUNIDADE FIEL</h4>
                            <p class="text-gray-500 text-sm">Construiu uma base de 1.000 inscritos focada em qualidade e não apenas quantidade.</p>
                        </div>
                    </div>
                    <div class="flex gap-6">
                        <div class="text-blue-500 font-black text-2xl">M&A</div>
                        <div>
                            <h4 class="font-bold text-white">EXPANSÃO POR AQUISIÇÃO</h4>
                            <p class="text-gray-500 text-sm">Liderou a aquisição estratégica da Joito Animation para fortalecer o braço técnico.</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Holding Ecosystem -->
    <section id="holding" class="py-32 px-6">
        <div class="max-w-7xl mx-auto">
            <div class="text-center mb-20">
                <h2 class="text-5xl font-black metallic-text mb-4">O ECOSSISTEMA 5.5.A</h2>
                <p class="text-gray-500 uppercase tracking-[0.3em] text-xs">Múltiplas Frentes, Uma Só Visão</p>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
                <!-- Studios -->
                <div class="glass-card p-10 rounded-xl">
                    <div class="text-blue-500 mb-6 text-3xl"><i class="fas fa-building"></i></div>
                    <h3 class="text-xl font-bold mb-4">5.5.A STUDIOS</h3>
                    <p class="text-gray-500 text-sm leading-relaxed mb-6">
                        A sede administrativa e núcleo criativo. Responsável pelo planejamento estratégico de todas as submarcas e gestão da marca principal.
                    </p>
                    <span class="text-[10px] text-blue-400 font-black tracking-widest uppercase">Núcleo Central</span>
                </div>

                <!-- Productions -->
                <div class="glass-card p-10 rounded-xl">
                    <div class="text-blue-500 mb-6 text-3xl"><i class="fas fa-camera-movie"></i></div>
                    <h3 class="text-xl font-bold mb-4">5.5.A PRODUCTIONS</h3>
                    <p class="text-gray-500 text-sm leading-relaxed mb-6">
                        Braço focado em conteúdo cinematográfico, curtas e o programa Filme Show. Onde a estética visual atinge seu ápice técnico.
                    </p>
                    <span class="text-[10px] text-blue-400 font-black tracking-widest uppercase">Conteúdo Visual</span>
                </div>

                <!-- Music -->
                <div class="glass-card p-10 rounded-xl border-blue-500/20">
                    <div class="text-blue-500 mb-6 text-3xl"><i class="fas fa-waveform-lines"></i></div>
                    <h3 class="text-xl font-bold mb-4">5.5.A MUSIC</h3>
                    <p class="text-gray-500 text-sm leading-relaxed mb-6">
                        Gravadora interna responsável pela identidade sonora. Produz trilhas originais, lo-fi e áudio imersivo para os projetos da holding.
                    </p>
                    <a href="https://www.youtube.com/@5.5.AMUSIC" target="_blank" class="text-blue-400 text-xs font-bold hover:underline uppercase">Ouvir Trilhas →</a>
                </div>

                <!-- Games -->
                <div class="glass-card p-10 rounded-xl">
                    <div class="text-blue-500 mb-6 text-3xl"><i class="fas fa-gamepad-modern"></i></div>
                    <h3 class="text-xl font-bold mb-4">5.5.A GAMES</h3>
                    <p class="text-gray-500 text-sm leading-relaxed mb-6">
                        Divisão voltada ao entretenimento interativo. Explora o desenvolvimento de experiências de jogo que expandem as narrativas da marca.
                    </p>
                    <span class="text-[10px] text-gray-600 font-black tracking-widest uppercase">Em Desenvolvimento</span>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contato" class="py-20 border-t border-white/5 text-center relative overflow-hidden">
        <div class="max-w-4xl mx-auto px-6">
            <h2 class="text-3xl font-black metallic-text mb-8">JUNTE-SE À ELITE</h2>
            <div class="flex flex-wrap justify-center gap-6 mb-12">
                <a href="https://www.youtube.com/@5.5.AOfficial" target="_blank" class="px-8 py-3 glass-card rounded-full flex items-center gap-3 hover:text-blue-500">
                    <i class="fab fa-youtube"></i> YouTube
                </a>
                <a href="https://www.instagram.com/david.alves_oficial_/" target="_blank" class="px-8 py-3 glass-card rounded-full flex items-center gap-3 hover:text-pink-500">
                    <i class="fab fa-instagram"></i> Instagram
                </a>
                <a href="https://discord.gg/55astudios" target="_blank" class="px-8 py-3 glass-card rounded-full flex items-center gap-3 hover:text-indigo-500">
                    <i class="fab fa-discord"></i> Discord
                </a>
            </div>
            <p class="text-gray-600 text-[10px] tracking-[0.5em] uppercase">
                5.5.A HOLDING | EST. 2025 | FUNDADO POR DAVID ALVES
            </p>
        </div>
    </section>

    <script>
        // Animação de entrada
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, { threshold: 0.1 });

        document.querySelectorAll('.glass-card').forEach(card => {
            card.style.opacity = '0';
            card.style.transform = 'translateY(30px)';
            card.style.transition = 'all 0.8s ease-out';
            observer.observe(card);
        });
    </script>
</body>
</html>

