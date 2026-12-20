<script lang="ts">
	import { onMount } from 'svelte';
	import '../../styles/jogar.css';

	type Idioma = 'pt' | 'en';

	let idioma: Idioma = 'en';

	onMount(() => {
		const idiomaSalvo = localStorage.getItem('idioma-jogo');
		if (idiomaSalvo === 'pt' || idiomaSalvo === 'en') {
			idioma = idiomaSalvo;
		}
		mensagem = traducoes[idioma].boasVindas;
	});

	const traducoes = {
		pt: {
			titulo: 'O ÚLTIMO HERÓI',
			subtitulo: 'A jornada por Alefgard',
			reino: 'Reino de Alefgard',
			heroi: 'HERÓI',
			guerreiro: 'GUERREIRO LENDÁRIO',
			nivel: 'Nível',
			vida: 'Vida',
			magia: 'Magia',
			ouro: 'Ouro',
			objetivo: 'OBJETIVO ATUAL',
			objetivoTexto: 'Explore o reino e encontre o Dragão de Bronze!',
			casa: 'CASA MISTERIOSA',
			castelo: 'CASTELO DE ALEFGARD',
			casaTexto: 'Uma pequena casa aparece diante de você. Deseja investigar?',
			casteloTexto: 'Os portões do castelo guardam segredos antigos. Deseja entrar?',
			investigar: 'INVESTIGAR',
			entrar: 'ENTRAR',
			continuar: 'CONTINUAR JORNADA',
			mapa: 'Mapa',
			inventario: 'Inventário',
			missoes: 'Missões',
			configuracoes: 'Configurações',
			exploracao: 'EXPLORAÇÃO',
			pocoes: 'Poções de vida',
			usarPocao: 'Usar poção (+40 HP)',
			reiniciar: 'Reiniciar aventura',
			menuInicial: '← Voltar ao menu',
			encontro: 'ENCONTRO!',
			vidaInimigo: 'Vida do inimigo:',
			atacar: 'Atacar',
			curar: 'Curar (10 MP)',
			fugir: 'Fugir',
			instrucao: 'Use as setas do teclado ou W A S D.',
			legendaHeroi: 'Herói',
			floresta: 'Floresta',
			agua: 'Água',
			pedra: 'Rocha',
			parede: 'Parede',
			campo: 'Campo',
			ponte: 'Ponte',
			legendaCasa: 'Casa',
			legendaCastelo: 'Castelo',
			legendaGoblin: 'Goblin',
			dragao: 'Dragão',
			bauTesouro: 'Baú de Tesouro',
			vidaCompleta: 'Sua vida já está completa!',
			magiaInsuficiente: 'Você não tem magia suficiente para curar!',
			derrotado: 'Você foi derrotado! Reinicie a aventura para tentar novamente.',
			painelAventura: 'AVENTURA',
			textoExploracao:
				'Descubra os segredos do reino, encontre tesouros e prepare-se para enfrentar o dragão.',
			missaoConcluida: 'Missão concluída: o Dragão de Bronze foi derrotado!',
			missaoPrincipal:
				'Missão principal: encontre o Dragão de Bronze e restaure a paz em Alefgard.',
			textoConfiguracoes:
				'Use as setas do teclado ou os controles na tela. Você também pode reiniciar a aventura.',
			caminhoBloqueado: 'O caminho está bloqueado!',
			instrucaoControles: 'Use as setas do teclado ou W A S D.',
			boasVindas: 'Bem-vindo a Alefgard! Explore o mapa e procure tesouros.',
			novaAventura: 'Nova aventura iniciada! Explore o reino.',
			limiteMapa: 'Você chegou ao limite do mapa.',
			explorando: 'Você continua explorando Alefgard...',
			bauEncontrado: 'Você encontrou um baú de tesouro e recebeu {valor} moedas de ouro!',
			casaEncontrada: 'Você encontrou uma casa. Deseja investigar?',
			casteloEncontrado: 'Você encontrou o Castelo de Alefgard. Deseja entrar?',
			casaInvestigada: 'Você encontrou abrigo! Sua jornada continua...',
			casteloInvestigado: 'As portas do castelo se abrem. Uma grande aventura espera por você!',
			saiuLocal: 'Você decidiu continuar sua jornada por Alefgard.',
			mensagemChefe: 'O Dragão de Bronze bloqueia seu caminho!',
			mensagemInimigo: 'Um inimigo apareceu! Escolha sua ação.',
			danoCausado: 'Você causou {dano} de dano em {inimigo}!',
			curaRealizada: 'Você recuperou {cura} pontos de vida!',
			contraAtaque: '{inimigo} contra-atacou e causou {dano} de dano.',
			semMagia: 'Você não tem magia suficiente para curar!',
			vitoriaFinal: 'VITÓRIA! Você derrotou o Dragão de Bronze e recuperou a paz de Alefgard!',
			vitoriaInimigo: 'Vitória! Você derrotou {inimigo} e recebeu {ouro} moedas de ouro.'
		},
		en: {
			titulo: 'THE LAST HERO',
			subtitulo: 'The Journey Through Alefgard',
			reino: 'Kingdom of Alefgard',
			heroi: 'HERO',
			guerreiro: 'LEGENDARY WARRIOR',
			nivel: 'Level',
			vida: 'Health',
			magia: 'Magic',
			ouro: 'Gold',
			objetivo: 'CURRENT OBJECTIVE',
			objetivoTexto: 'Explore the kingdom and find the Bronze Dragon!',
			casa: 'MYSTERIOUS HOUSE',
			castelo: 'CASTLE OF ALEFGARD',
			casaTexto: 'A small house appears before you. Would you like to investigate?',
			casteloTexto: 'The castle gates hold ancient secrets. Would you like to enter?',
			investigar: 'INVESTIGATE',
			entrar: 'ENTER',
			continuar: 'CONTINUE JOURNEY',
			mapa: 'Map',
			inventario: 'Inventory',
			missoes: 'Missions',
			configuracoes: 'Settings',
			exploracao: 'EXPLORATION',
			pocoes: 'Health potions',
			usarPocao: 'Use potion (+40 HP)',
			reiniciar: 'Restart adventure',
			menuInicial: '← Back to Menu',
			encontro: 'ENCOUNTER!',
			vidaInimigo: 'Enemy health:',
			atacar: 'Attack',
			curar: 'Heal (10 MP)',
			fugir: 'Flee',
			instrucao: 'Use the arrow keys or W A S D.',
			legendaHeroi: 'Hero',
			floresta: 'Forest',
			agua: 'Water',
			pedra: 'Rock',
			parede: 'Wall',
			campo: 'Field',
			ponte: 'Bridge',
			legendaCasa: 'House',
			legendaCastelo: 'Castle',
			legendaGoblin: 'Goblin',
			dragao: 'Dragon',
			bauTesouro: 'Treasure Chest',
			vidaCompleta: 'Your health is already full!',
			magiaInsuficiente: 'You do not have enough magic to heal!',
			derrotado: 'You have been defeated! Restart the adventure to try again.',
			painelAventura: 'ADVENTURE',
			textoExploracao:
				'Discover the secrets of the kingdom, find treasures and prepare to face the dragon.',
			missaoConcluida: 'Mission completed: the Bronze Dragon has been defeated!',
			missaoPrincipal: 'Main mission: find the Bronze Dragon and restore peace to Alefgard.',
			textoConfiguracoes:
				'Use the arrow keys or the on-screen controls. You can also restart the adventure.',
			caminhoBloqueado: 'The path is blocked!',
			instrucaoControles: 'Use the arrow keys or W A S D.',
			boasVindas: 'Welcome to Alefgard! Explore the map and search for treasures.',
			novaAventura: 'New adventure started! Explore the kingdom.',
			limiteMapa: 'You have reached the edge of the map.',
			explorando: 'You continue exploring Alefgard...',
			bauEncontrado: 'You found a treasure chest and received {valor} gold coins!',
			casaEncontrada: 'You found a house. Would you like to investigate?',
			casteloEncontrado: 'You found the Castle of Alefgard. Would you like to enter?',
			casaInvestigada: 'You found shelter! Your journey continues...',
			casteloInvestigado: 'The castle doors open. A great adventure awaits you!',
			saiuLocal: 'You decided to continue your journey through Alefgard.',
			mensagemChefe: 'The Bronze Dragon blocks your path!',
			mensagemInimigo: 'An enemy appeared! Choose your action.',
			danoCausado: 'You dealt {dano} damage to {inimigo}!',
			curaRealizada: 'You recovered {cura} health points!',
			contraAtaque: '{inimigo} counterattacked and dealt {dano} damage.',
			semMagia: 'Você não tem magia suficiente para curar!',
			vitoriaFinal: 'VITÓRIA! Você derrotou o Dragão de Bronze e recuperou a paz de Alefgard!',
			vitoriaInimigo: 'Vitória! Você derrotou {inimigo} e recebeu {ouro} moedas de ouro.'
		}
	};
	$: textos = traducoes[idioma];
	$: console.log('Idioma:', idioma, 'Painel:', textos.painelAventura);
	function t(chave: keyof typeof traducoes.pt): string {
		return traducoes[idioma][chave];
	}

	/* === THE LAST HERO — SISTEMA DE EXPLORAÇÃO === */

	type Terreno =
		| 'floresta'
		| 'agua'
		| 'pedra'
		| 'parede'
		| 'ponte'
		| 'casa'
		| 'castelo'
		| 'campo'
		| 'bau-tesouro';

	type Direcao = 'up' | 'down' | 'left' | 'right';

	type AcaoMenu = 'map' | 'inventory' | 'missions' | 'settings';
/*parte aonde indica as propiedades de cada objeto ex: data: number*/
	interface Coordenada {
		linha: number;
		coluna: number;
	}

	interface Heroi extends Coordenada {
		hp: number;
		hpMax: number;
		mp: number;
		mpMax: number;
		nivel: number;
		ouro: number;
		pocoes: number;
		xp: number;
	}

	interface Inimigo extends Coordenada {
		id: string;
		nome: string;
		imagem: string;
		hp: number;
		hpMax: number;
		ataque: number;
		xp: number;
		ouro: number;
		chefe: boolean;
	}

	interface BauTesouro extends Coordenada {
		valor: number;
	}

	/* === MAPA LÓGICO: 7 LINHAS × 9 COLUNAS === */

	/*
	 * Esta matriz controla a movimentação e as colisões.
	 * A imagem visual completa do mapa é carregada pelo CSS.
	 */

	const mapaInicial: Terreno[][] = [
		// Linha 0
		[
			'floresta',
			'floresta',
			'pedra',
			'floresta',
			'agua',
			'floresta',
			'floresta',
			'parede',
			'pedra'
		],

		// Linha 1 — Casa superior e castelo
		['casa', 'campo', 'campo', 'campo', 'ponte', 'pedra', 'parede', 'castelo', 'parede'],

		// Linha 2 — Caminho e ponte superior
		['campo', 'campo', 'campo', 'agua', 'ponte', 'campo', 'pedra', 'campo', 'floresta'],

		// Linha 3 — Margem do rio e floresta
		['campo', 'agua', 'agua', 'floresta', 'campo', 'campo', 'floresta', 'floresta', 'floresta'],

		// Linha 4 — Ponte central e montanha
		['agua', 'agua', 'ponte', 'campo', 'campo', 'pedra', 'floresta', 'parede', 'parede'],

		// Linha 5 — Casa inferior e caminho
		['parede', 'parede', 'agua', 'campo', 'floresta', 'floresta', 'floresta', 'campo', 'casa'],

		// Linha 6 — Rio, floresta e montanha
		['floresta', 'floresta', 'agua', 'agua', 'agua', 'agua', 'floresta', 'campo', 'pedra']
	];

	/* === ESTADO INICIAL DO HERÓI === */

	const heroiInicial: Heroi = {
		linha: 3,
		coluna: 4,
		hp: 100,
		hpMax: 100,
		mp: 50,
		mpMax: 50,
		nivel: 1,
		ouro: 0,
		pocoes: 3,
		xp: 0
	};// e o quanto de cada coisa ele tem inicialmente

	/* === INIMIGOS INICIAIS === */

	const inimigosIniciais: Inimigo[] = [
		{
			id: 'goblin',
			nome: 'Goblin',
			imagem: '/images/goblin.png',
			linha: 1,
			coluna: 2,
			hp: 40,
			hpMax: 40,
			ataque: 8,
			xp: 20,
			ouro: 15,
			chefe: false
		},
		{
			id: 'dragao',
			nome: 'Dragão de Bronze',
			imagem: '/images/dragao.png',
			linha: 3,
			coluna: 8,
			hp: 100,
			hpMax: 100,
			ataque: 15,
			xp: 100,
			ouro: 100,
			chefe: true
		}
	];

	/* === ESTADO DO JOGO === */

	let heroi: Heroi = { ...heroiInicial };
	let localAtual: 'casa' | 'castelo' | null = null;
	let bausTesouro: BauTesouro[] = [//o heroi só pode estar em castelo casa ou null(caminho) 
		{
			linha: 5,
			coluna: 3,
			valor: 10
		}// localizaçao do bau
	];
//cria lista de inimigos para que modificar os inimigos durante o jogo sem alterar a lista original
	let inimigos: Inimigo[] = inimigosIniciais.map((inimigo) => ({
		...inimigo
	}));

	let inimigoAtual: Inimigo | null = null;
	let destinoPendente: Coordenada | null = null;//começa sem destino

	let jogoEncerrado = false;
	let vitoriaFinal = false;//sem vitoria = jogo nao acaba

	let mensagem = '';

	let menuAtual: AcaoMenu = 'map';

	/* === FUNÇÕES AUXILIARES === */

	function descricaoTerreno(terreno: Terreno): string {
		const descricoes: Record<Terreno, keyof typeof traducoes.pt> = {
			floresta: 'floresta',
			agua: 'agua',
			pedra: 'pedra',
			parede: 'parede',
			ponte: 'ponte',
			casa: 'legendaCasa',
			castelo: 'legendaCastelo',
			campo: 'campo',
			'bau-tesouro': 'bauTesouro'
		};

		return t(descricoes[terreno]);
	}

	function obterInimigo(linha: number, coluna: number): Inimigo | undefined {
		return inimigos.find((inimigo) => inimigo.linha === linha && inimigo.coluna === coluna);
	}

	function obterBauTesouro(linha: number, coluna: number): BauTesouro | undefined {
		return bausTesouro.find((bau) => bau.linha === linha && bau.coluna === coluna);
	}

	function descricaoDaCelula(terreno: Terreno, linha: number, coluna: number): string {
		if (heroi.linha === linha && heroi.coluna === coluna) {
			return 'Herói';
		}

		const inimigo = obterInimigo(linha, coluna);

		if (inimigo) {
			return inimigo.nome;
		}

		const bau = obterBauTesouro(linha, coluna);

		if (bau) {
			return 'Baú de Tesouro';
		}

		return descricaoTerreno(terreno);
	}

	/* === INICIALIZAÇÃO / REINÍCIO === */

	function iniciarJogo(): void {
		heroi = { ...heroiInicial };

		bausTesouro = [
			{
				linha: 5,
				coluna: 3,
				valor: 10
			}
		];

		inimigos = inimigosIniciais.map((inimigo) => ({
			...inimigo
		}));

		inimigoAtual = null;
		destinoPendente = null;

		jogoEncerrado = false;
		vitoriaFinal = false;

		menuAtual = 'map';

		mensagem = textos.boasVindas;
	}

	function reiniciarAventura(): void {
		if (confirm('Deseja reiniciar a aventura? Todo o progresso será perdido.')) {
			iniciarJogo();
			mensagem = textos.novaAventura;
		}
	}

	/* === MOVIMENTAÇÃO === */

	function moverHeroi(direcao: Direcao): void {
		if (jogoEncerrado || inimigoAtual) return;

		const movimentos: Record<Direcao, [number, number]> = {
			up: [-1, 0],
			down: [1, 0],
			left: [0, -1],
			right: [0, 1]
		};

		const [deltaLinha, deltaColuna] = movimentos[direcao];

		const novaLinha = heroi.linha + deltaLinha;
		const novaColuna = heroi.coluna + deltaColuna;

		/* === LIMITES DO MAPA === */

		if (
			novaLinha < 0 ||
			novaLinha >= mapaInicial.length ||
			novaColuna < 0 ||
			novaColuna >= mapaInicial[0].length
		) {
			mensagem = textos.limiteMapa;
			return;
		}

		const terreno = mapaInicial[novaLinha][novaColuna];

		/* === TERRENOS INTRANSPONÍVEIS === */

		if (terreno === 'agua' || terreno === 'pedra' || terreno === 'parede') {
			mensagem = textos.caminhoBloqueado;
			return;
		}
		/* === VERIFICA INIMIGO === */

		const inimigo = obterInimigo(novaLinha, novaColuna);

		if (inimigo) {
			destinoPendente = {
				linha: novaLinha,
				coluna: novaColuna
			};

			iniciarBatalha(inimigo);
			return;
		}

		/* === MOVIMENTO PERMITIDO === */

		heroi = {
			...heroi,
			linha: novaLinha,
			coluna: novaColuna
		};

		/* === COLETA DE BAÚS DE TESOURO === */

		const indiceBau = bausTesouro.findIndex(
			(bau) => bau.linha === novaLinha && bau.coluna === novaColuna
		);

		if (indiceBau !== -1) {
			const bau = bausTesouro[indiceBau];

			bausTesouro = bausTesouro.filter((_, indice) => indice !== indiceBau);

			heroi = {
				...heroi,
				ouro: heroi.ouro + bau.valor
			};

			mensagem = textos.bauEncontrado.replace('{valor}', String(bau.valor));
		} else if (terreno === 'casa') {
			localAtual = 'casa';
			mensagem = textos.casaEncontrada;
		} else if (terreno === 'castelo') {
			localAtual = 'castelo';
			mensagem = textos.casteloEncontrado;
		} else {
			localAtual = null;
			mensagem = textos.explorando;
		}
	}

	function investigarLocal(): void {
		if (localAtual === 'casa') {
			mensagem = textos.casaInvestigada;
		} else if (localAtual === 'castelo') {
			mensagem = textos.casteloInvestigado;
		}

		localAtual = null;
	}

	function sairDoLocal(): void {
		localAtual = null;
		mensagem = textos.saiuLocal;
	}

	/* === CONTROLES DO TECLADO === */

	function onKeyDown(evento: KeyboardEvent): void {
		const teclas: Record<string, Direcao> = {
			ArrowUp: 'up',
			ArrowDown: 'down',
			ArrowLeft: 'left',
			ArrowRight: 'right',
			w: 'up',
			s: 'down',
			a: 'left',
			d: 'right',
			W: 'up',
			S: 'down',
			A: 'left',
			D: 'right'
		};

		const direcao = teclas[evento.key];

		if (!direcao) return;

		if (inimigoAtual) {
			evento.preventDefault();
			return;
		}

		if (jogoEncerrado) return;

		evento.preventDefault();
		moverHeroi(direcao);
	}

	/* === COMBATE === */

	function iniciarBatalha(inimigo: Inimigo): void {
		inimigoAtual = inimigo;

		mensagem = inimigo.chefe ? textos.mensagemChefe : textos.mensagemInimigo;
	}

	function atacar(): void {
		if (!inimigoAtual || jogoEncerrado) return;

		const dano = Math.floor(Math.random() * 11) + 15;

		inimigos = inimigos.map((inimigo) => {
			if (inimigo.id !== inimigoAtual?.id) {
				return inimigo;
			}

			return {
				...inimigo,
				hp: Math.max(0, inimigo.hp - dano)
			};
		});

		inimigoAtual = inimigos.find((inimigo) => inimigo.id === inimigoAtual?.id) ?? null;

		if (!inimigoAtual) return;

		if (inimigoAtual.hp <= 0) {
			vencerBatalha();
			return;
		}

		const mensagemAtaque = textos.danoCausado
			.replace('{dano}', String(dano))
			.replace('{inimigo}', inimigoAtual.nome);

		receberContraAtaque(mensagemAtaque);
	}

	function curar(): void {
		if (!inimigoAtual || jogoEncerrado) return;

		if (heroi.mp < 10) {
			mensagem = textos.semMagia;
			return;
		}

		if (heroi.hp === heroi.hpMax) {
			mensagem = textos.vidaCompleta;
			return;
		}

		const cura = Math.min(30, heroi.hpMax - heroi.hp);

		heroi = {
			...heroi,
			mp: heroi.mp - 10,
			hp: heroi.hp + cura
		};

		const mensagemCura = textos.curaRealizada.replace('{cura}', String(cura));

		receberContraAtaque(mensagemCura);
	}
	function receberContraAtaque(textoAnterior: string): void {
		if (!inimigoAtual) return;

		const dano = inimigoAtual.ataque;

		heroi = {
			...heroi,
			hp: Math.max(0, heroi.hp - dano)
		};

		if (heroi.hp <= 0) {
			mensagem = textos.derrotado;

			jogoEncerrado = true;
			return;
		}

		const mensagemInimigo = textos.contraAtaque
			.replace('{inimigo}', inimigoAtual.nome)
			.replace('{dano}', String(dano));

		mensagem = `${textoAnterior} ${mensagemInimigo}`;
	}

	function vencerBatalha(): void {
		if (!inimigoAtual) return;

		const inimigoDerrotado = inimigoAtual;

		heroi = {
			...heroi,
			xp: heroi.xp + inimigoDerrotado.xp,
			ouro: heroi.ouro + inimigoDerrotado.ouro
		};

		inimigos = inimigos.filter((inimigo) => inimigo.id !== inimigoDerrotado.id);

		/* === OCUPA A POSIÇÃO DO INIMIGO === */

		if (destinoPendente) {
			heroi = {
				...heroi,
				linha: destinoPendente.linha,
				coluna: destinoPendente.coluna
			};
		}

		const eraChefe = inimigoDerrotado.chefe;

		inimigoAtual = null;
		destinoPendente = null;

		/* === EVOLUÇÃO DO HERÓI === */

		if (heroi.xp >= 20 && heroi.nivel === 1) {
			heroi = {
				...heroi,
				nivel: 2,
				hpMax: heroi.hpMax + 20,
				mpMax: heroi.mpMax + 10,
				hp: heroi.hpMax + 20,
				mp: heroi.mpMax + 10
			};
		}

		/* === VITÓRIA FINAL === */

		if (eraChefe) {
			vitoriaFinal = true;
			jogoEncerrado = true;

			mensagem = textos.vitoriaFinal;
		} else {
			mensagem = textos.vitoriaInimigo
				.replace('{inimigo}', inimigoDerrotado.nome)
				.replace('{ouro}', String(inimigoDerrotado.ouro));
		}

		menuAtual = 'map';
	}

	function fugir(): void {
		if (!inimigoAtual || jogoEncerrado) return;

		const nome = inimigoAtual.nome;

		inimigoAtual = null;
		destinoPendente = null;

		mensagem = `Você fugiu do combate contra ${nome}. Tente outra rota!`;
	}

	/* === INVENTÁRIO === */

	function usarPocao(): void {
		if (heroi.pocoes <= 0 || heroi.hp >= heroi.hpMax || jogoEncerrado) {
			return;
		}

		heroi = {
			...heroi,
			pocoes: heroi.pocoes - 1,
			hp: Math.min(heroi.hpMax, heroi.hp + 40)
		};

		mensagem = 'Você usou uma poção de vida!';
	}

	/* === MENU DA AVENTURA === */

	function mostrarMenu(acao: AcaoMenu): void {
		menuAtual = acao;
	}

	$: textoMenuAtual = (() => {
		if (menuAtual === 'map') {
			return traducoes[idioma].textoExploracao;
		}

		if (menuAtual === 'inventory') {
			return `${traducoes[idioma].pocoes}: ${heroi.pocoes}. ${traducoes[idioma].ouro}: ${heroi.ouro}.`;
		}

		if (menuAtual === 'missions') {
			return vitoriaFinal ? traducoes[idioma].missaoConcluida : traducoes[idioma].missaoPrincipal;
		}

		return traducoes[idioma].textoConfiguracoes;
	})();
</script>

<svelte:window on:keydown={onKeyDown} />

<div class="pagina-jogo">
	<!-- CABEÇALHO -->

	<header class="topbar">
		<div class="brand">
			<div class="brand-icon">
				<img src="/images/brasao-alefgard.png" alt="Brasão de Alefgard" />
			</div>

			<div class="brand-text">
				<h1>{textos.titulo}</h1>
				<p>{textos.subtitulo}</p>
			</div>
		</div>

		<div class="location">
			📍 {textos.reino}
		</div>
	</header>

	<!-- LAYOUT PRINCIPAL -->

	<main class="game-layout">
		<!-- PAINEL DO HERÓI -->

		<aside class="painel-heroi">
			<h2>{textos.heroi}</h2>

			<div class="retrato-heroi">
				<img src="/images/heroi.png" alt="Herói de Alefgard" class="retrato-imagem" />
			</div>

			<h3>{textos.guerreiro}</h3>

			<p class="nivel">
				{textos.nivel}
				{heroi.nivel}
			</p>

			<div class="status-heroi">
				<div class="status-titulo">
					<span>{heroi.hp}/{heroi.hpMax}</span>
				</div>

				<div class="barra-status">
					<div class="barra-vida" style={`width: ${(heroi.hp / heroi.hpMax) * 100}%`}></div>
				</div>

				<div class="status-titulo">
					<span>💧 {textos.magia}</span>
					<span>{heroi.mp}/{heroi.mpMax}</span>
				</div>

				<div class="barra-status">
					<div class="barra-magia" style={`width: ${(heroi.mp / heroi.mpMax) * 100}%`}></div>
				</div>
			</div>

			<div class="ouro">
				🪙 {textos.ouro}: {heroi.ouro}
			</div>

			<div class="objetivo-atual">
				<h3>{textos.objetivo}</h3>

				<p>{textos.objetivoTexto}</p>
			</div>
		</aside>

		<!-- ÁREA CENTRAL: MAPA E CONTROLES -->

		<section class="area-exploracao">
			{#if localAtual !== null}
				<div class="interacao-local">
					<h2>
						{localAtual === 'casa' ? textos.casa : textos.castelo}
					</h2>

					<p>
						{localAtual === 'casa' ? textos.casaTexto : textos.casteloTexto}
					</p>

					<div class="acoes-local">
						<button class="secondary-btn" on:click={investigarLocal}>
							{localAtual === 'casa' ? textos.investigar : textos.entrar}
						</button>

						<button class="secondary-btn" on:click={sairDoLocal}> {textos.continuar} </button>
					</div>
				</div>
			{/if}

			<!-- MAPA COMPLETO -->

			<div class="mapa-novo">
				<!--
					A imagem completa do mapa fica no CSS.
					A grade abaixo é transparente e serve para
					posicionar os personagens e controlar colisões.
				-->

				<div class="grade-nova" role="grid" aria-label="Mapa do reino de Alefgard">
					{#each mapaInicial as linha, i}
						{#each linha as terreno, j}
							<div
								class="tile-mapa"
								class:tile-heroi={heroi.linha === i && heroi.coluna === j}
								class:tile-inimigo={obterInimigo(i, j) !== undefined}
								class:tile-bau={obterBauTesouro(i, j) !== undefined}
								role="gridcell"
								title={descricaoDaCelula(terreno, i, j)}
								aria-label={descricaoDaCelula(terreno, i, j)}
							>
								{#if heroi.linha === i && heroi.coluna === j}
									<!-- IMAGEM DO HERÓI -->
									<img
										src="/images/heroi.png"
										alt="Herói de Alefgard"
										class="sprite-mapa sprite-heroi"
									/>
								{:else if obterInimigo(i, j)}
									<!-- IMAGEM DO INIMIGO -->
									<img
										src={obterInimigo(i, j)?.imagem ?? '/images/goblin.png'}
										alt={obterInimigo(i, j)?.nome ?? 'Inimigo'}
										class="sprite-mapa sprite-inimigo"
									/>
								{:else if obterBauTesouro(i, j)}
									<!-- IMAGEM DO BAÚ -->
									<img
										src="/images/bau-tesouro.png"
										alt="Baú de tesouro"
										class="sprite-mapa sprite-tesouro"
									/>
								{/if}
							</div>
						{/each}
					{/each}
				</div>
			</div>

			<!-- LEGENDA -->

			<div class="legenda-nova">
				<span>
					<img src="/images/heroi.png" alt="Herói" class="legenda-imagem" />
					{textos.legendaHeroi}
				</span>
				<span>🌲 {textos.floresta}</span>
				<span>🌊 {textos.agua}</span>
				<span>🪨 {textos.pedra}</span>
				<span>🏠 {textos.legendaCasa}</span>
				<span>🏰 {textos.legendaCastelo}</span>
				<span>
					<img src="/images/goblin.png" alt="Goblin" class="legenda-imagem" />
					{textos.legendaGoblin}
				</span>

				<span>
					<img src="/images/dragao.png" alt="Dragão" class="legenda-imagem" />
					{textos.dragao}
				</span>
				<span>💰 {textos.bauTesouro}</span>
			</div>

			<!-- MENSAGEM -->

			<div class="mensagem-aventura" role="status" aria-live="polite">
				{mensagem}
			</div>

			<!-- CONTROLES DE MOVIMENTAÇÃO -->

			<div class="controles">
				<button
					type="button"
					class="controle cima"
					on:click={() => moverHeroi('up')}
					disabled={jogoEncerrado || inimigoAtual !== null}
					aria-label="Mover para cima"
				>
					▲
				</button>

				<div class="linha-controles">
					<button
						type="button"
						class="controle"
						on:click={() => moverHeroi('left')}
						disabled={jogoEncerrado || inimigoAtual !== null}
						aria-label="Mover para esquerda"
					>
						◀
					</button>

					<span class="controle-centro"> 🧭 </span>

					<button
						type="button"
						class="controle"
						on:click={() => moverHeroi('right')}
						disabled={jogoEncerrado || inimigoAtual !== null}
						aria-label="Mover para direita"
					>
						▶
					</button>
				</div>

				<button
					type="button"
					class="controle baixo"
					on:click={() => moverHeroi('down')}
					disabled={jogoEncerrado || inimigoAtual !== null}
					aria-label="Mover para baixo"
				>
					▼
				</button>
			</div>

			<p class="instrucao">{textos.instrucaoControles}</p>
		</section>

		<!-- PAINEL DE AVENTURA -->

		<aside class="painel-aventura">
			<h2>{textos.painelAventura}</h2>

			<nav class="menu-aventura">
				<button
					type="button"
					class="item-aventura"
					class:ativo={menuAtual === 'map'}
					on:click={() => mostrarMenu('map')}
				>
					🗺️ {textos.mapa}
				</button>

				<button
					type="button"
					class="item-aventura"
					class:ativo={menuAtual === 'inventory'}
					on:click={() => mostrarMenu('inventory')}
				>
					🎒 {textos.inventario}
				</button>

				<button
					type="button"
					class="item-aventura"
					class:ativo={menuAtual === 'missions'}
					on:click={() => mostrarMenu('missions')}
				>
					📜 {textos.missoes}
				</button>

				<button
					type="button"
					class="item-aventura"
					class:ativo={menuAtual === 'settings'}
					on:click={() => mostrarMenu('settings')}
				>
					⚙️ {textos.configuracoes}
				</button>
			</nav>

			<div class="exploracao-info">
				{#if menuAtual === 'map'}
					<h3>{textos.exploracao}</h3>

					<p>
						{textoMenuAtual}
					</p>
				{:else if menuAtual === 'inventory'}
					<h3>{textos.inventario.toUpperCase()}</h3>

					<p>
						{textos.pocoes}: {heroi.pocoes}.
						{textos.ouro}: {heroi.ouro}.
					</p>

					<button
						type="button"
						class="secondary-btn"
						on:click={usarPocao}
						disabled={heroi.pocoes <= 0 || heroi.hp >= heroi.hpMax || jogoEncerrado}
					>
						🧪 {textos.usarPocao} (+40 HP)
					</button>
				{:else if menuAtual === 'missions'}
					<h3>{textos.missoes.toUpperCase()}</h3>
					<p>
						{textoMenuAtual}
					</p>
				{:else}
					<h3>{textos.configuracoes.toUpperCase()}</h3>

					<p>
						{textoMenuAtual}
					</p>
				{/if}
			</div>

			<button type="button" class="botao-reiniciar" on:click={reiniciarAventura}>
				↻ {textos.reiniciar}
			</button>

			<a class="botao-menu-inicial" href="/">
				{textos.menuInicial}
			</a>
		</aside>
	</main>

	<!-- JANELA DE BATALHA: FORA DO MAIN -->

	{#if inimigoAtual}
		<div class="battle-modal">
			<div class="battle-box">
				<div class="battle-encounter">{textos.encontro}</div>

				<h2 id="battle-title">
					{inimigoAtual.nome}
				</h2>

				<div class="battle-enemy">
					<img src={inimigoAtual.imagem} alt={inimigoAtual.nome} class="imagem-batalha" />
				</div>

				<p class="battle-hp">
					{textos.vidaInimigo}
					{inimigoAtual.hp}/{inimigoAtual.hpMax}
				</p>

				<div class="battle-hp-bar">
					<div
						class="enemy-fill"
						style={`width: ${Math.max(0, (inimigoAtual.hp / inimigoAtual.hpMax) * 100)}%`}
					></div>
				</div>

				<p class="battle-message">
					{inimigoAtual.chefe ? textos.mensagemChefe : textos.mensagemInimigo}
				</p>

				<div class="battle-actions">
					<button type="button" class="battle-attack" on:click={atacar} disabled={jogoEncerrado}>
						⚔️ {textos.atacar}
					</button>

					<button type="button" class="battle-heal" on:click={curar} disabled={jogoEncerrado}>
						✨ {textos.curar}
					</button>

					<button type="button" class="battle-flee" on:click={fugir} disabled={jogoEncerrado}>
						🏃 {textos.fugir}
					</button>
				</div>
			</div>
		</div>
	{/if}
</div>
