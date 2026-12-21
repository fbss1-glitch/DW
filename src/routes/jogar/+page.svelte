<script lang="ts">
	// Importa recursos do Svelte e os estilos da página do jogo.
	import { onMount } from 'svelte';
	import '../../styles/jogar.css';

	// Define os idiomas disponíveis: português (pt) ou inglês (en).
	type Idioma = 'pt' | 'en';

	// Guarda o idioma atual da interface; começa em inglês.
	let idioma: Idioma = 'en';

	// Executa quando o componente é montado no navegador.
	onMount(() => {
		// Recupera o idioma salvo anteriormente no navegador.
		const idiomaSalvo = localStorage.getItem('idioma-jogo');
		// Usa o idioma salvo somente se for pt ou en.
		if (idiomaSalvo === 'pt' || idiomaSalvo === 'en') {
			idioma = idiomaSalvo;
		}
		// Exibe a mensagem de boas-vindas no idioma escolhido.
		mensagem = traducoes[idioma].boasVindas;
	});

	// Guarda os textos da interface em português e inglês.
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
	// Atualiza os textos sempre que o idioma muda.
	$: textos = traducoes[idioma];
	// Mostra no console o idioma e o painel atual durante o desenvolvimento.
	$: console.log('Idioma:', idioma, 'Painel:', textos.painelAventura);
	// Retorna o texto da chave no idioma atual.
	function t(chave: keyof typeof traducoes.pt): string {
		return traducoes[idioma][chave];
	}

	/* === THE LAST HERO — SISTEMA DE EXPLORAÇÃO === */

	// Tipos de terreno que podem existir em uma célula do mapa.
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

	// Direções possíveis de movimento do herói.
	type Direcao = 'up' | 'down' | 'left' | 'right';

	// Opções disponíveis no menu da aventura.
	type AcaoMenu = 'map' | 'inventory' | 'missions' | 'settings';
/*parte aonde indica as propiedades de cada objeto ex: data: number*/
	interface Coordenada {
		linha: number;
		coluna: number;
	}

	// Define as propriedades do herói e herda a posição de Coordenada.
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

	// Define as propriedades de cada inimigo, incluindo sua posição no mapa.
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

	// Define a posição e o valor de um baú de tesouro.
	interface BauTesouro extends Coordenada {
		valor: number;
	}

	/* === MAPA LÓGICO: 7 LINHAS × 9 COLUNAS === */

	/*
	 * Esta matriz controla a movimentação e as colisões.
	 * A imagem visual completa do mapa é carregada pelo CSS.
	 */

	// Cada item da matriz representa o terreno de uma célula do mapa.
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

	// Guarda a posição e os atributos iniciais do herói.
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

	// Guarda os inimigos que começam no mapa e seus atributos.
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

	// Cópia do herói inicial que será alterada durante o jogo.
	let heroi: Heroi = { ...heroiInicial };
	// Indica se o herói está em uma casa, em um castelo ou no caminho.
	let localAtual: 'casa' | 'castelo' | null = null;
	// Lista dos baús que ainda não foram coletados.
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

	// Inimigo com qual o herói está lutando; null quando não há batalha.
	let inimigoAtual: Inimigo | null = null;
	// Guarda para onde o herói quer ir antes de uma batalha.
	let destinoPendente: Coordenada | null = null;//começa sem destino

	// Indica se a partida terminou.
	let jogoEncerrado = false;
	// Indica se o herói derrotou o chefe e completou a aventura.
	let vitoriaFinal = false;//sem vitoria = jogo nao acaba

	// Texto da mensagem exibido ao jogador.
	let mensagem = '';

	// Menu atualmente selecionado.
	let menuAtual: AcaoMenu = 'map';

	/* === FUNÇÕES AUXILIARES === */

	// Converte o tipo do terreno na descrição que será exibida ao jogador.
	function descricaoTerreno(terreno: Terreno): string {// qual descriçao deve aparecer 
		// Associa cada terreno a uma chave de texto.
		const descricoes: Record<Terreno, keyof typeof traducoes.pt> = {//em cada celula do mapa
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

		// Busca a tradução no idioma atual.
		return t(descricoes[terreno]);
	}
//procura o inimigo que esteja na linha e coluna informadas
	function obterInimigo(linha: number, coluna: number): Inimigo | undefined {
		return inimigos.find((inimigo) => inimigo.linha === linha && inimigo.coluna === coluna);
	}
//underfined = nao encontrou inimigo
	function obterBauTesouro(linha: number, coluna: number): BauTesouro | undefined {
		return bausTesouro.find((bau) => bau.linha === linha && bau.coluna === coluna);
	}
// mesmo com o bau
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
	}//decide mostra a celula do heroi, inimigo, bau ou terreno nesta prioridade

	/* === INICIALIZAÇÃO / REINÍCIO === */

	// Restaura os valores iniciais para começar uma nova partida.
	function iniciarJogo(): void {// nao retorna nada só prepara o estado do jogo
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

		// Limpa o inimigo e o destino da batalha anterior.
		inimigoAtual = null;
		destinoPendente = null;

		// Reabre a partida e remove a vitória final anterior.
		jogoEncerrado = false;
		vitoriaFinal = false;

		// Abre o menu do mapa.
		menuAtual = 'map';

		// Exibe a mensagem de boas-vindas.
		mensagem = textos.boasVindas;
	}// praticamente restaura tudo na reinicializaçao

	// Pede confirmação antes de apagar o progresso da partida.
	function reiniciarAventura(): void {
		if (confirm('Deseja reiniciar a aventura? Todo o progresso será perdido.')) {
			// Se confirmado, reinicia o jogo e exibe a mensagem de nova aventura.
			iniciarJogo();
			mensagem = textos.novaAventura;
		}
	}

	/* === MOVIMENTAÇÃO === */
//Calcula e Valida o proximo movimento do Heroi
	function moverHeroi(direcao: Direcao): void {
		if (jogoEncerrado || inimigoAtual) return;//o heroi nao move se inimigo esta perto
//ou jogo terminado
		const movimentos: Record<Direcao, [number, number]> = {
			up: [-1, 0],
			down: [1, 0],
			left: [0, -1],
			right: [0, 1]
		};//Define quanto cada direção altera a posição

		// Pega o deslocamento correspondente à direção escolhida.
		const [deltaLinha, deltaColuna] = movimentos[direcao];

		// Calcula a posição que o herói tentará alcançar.
		const novaLinha = heroi.linha + deltaLinha;
		const novaColuna = heroi.coluna + deltaColuna;

		/* === LIMITES DO MAPA === */
//Verifica se a posiçao nao saiu do mapa
		if (
			novaLinha < 0 ||
			novaLinha >= mapaInicial.length ||
			novaColuna < 0 ||
			novaColuna >= mapaInicial[0].length
		) {
			// Se saiu do mapa, mostra a mensagem e não move o herói.
			mensagem = textos.limiteMapa;
			return;
		}

		// Descobre o terreno da célula de destino.
		const terreno = mapaInicial[novaLinha][novaColuna];

		/* === TERRENOS INTRANSPONÍVEIS === */

		// Água, pedra e parede não podem ser atravessadas.
		if (terreno === 'agua' || terreno === 'pedra' || terreno === 'parede') {
			mensagem = textos.caminhoBloqueado;
			return;
		}
		/* === VERIFICA INIMIGO === */

		// Procura um inimigo na célula de destino.
		const inimigo = obterInimigo(novaLinha, novaColuna);

		if (inimigo) {
			// Guarda o destino para o herói poder entrar nela após a batalha.
			destinoPendente = {
				linha: novaLinha,
				coluna: novaColuna
			};

			// Inicia a batalha e impede o movimento comum neste momento.
			iniciarBatalha(inimigo);
			return;
		}

		/* === MOVIMENTO PERMITIDO === */

		// Sem obstáculos, atualiza a posição do herói sem alterar os outros atributos.
		heroi = {
			...heroi,
			linha: novaLinha,
			coluna: novaColuna
		};

		/* === COLETA DE BAÚS DE TESOURO === */

		// Procura um baú na célula para onde o herói se moveu.
		const indiceBau = bausTesouro.findIndex(
			(bau) => bau.linha === novaLinha && bau.coluna === novaColuna
		);

		if (indiceBau !== -1) {
			const bau = bausTesouro[indiceBau];

			// Remove o baú coletado da lista.
			bausTesouro = bausTesouro.filter((_, indice) => indice !== indiceBau);

			// Adiciona o valor do baú ao ouro do herói.
			heroi = {
				...heroi,
				ouro: heroi.ouro + bau.valor
			};

			// Exibe a quantidade de ouro recebida.
			mensagem = textos.bauEncontrado.replace('{valor}', String(bau.valor));
		} else if (terreno === 'casa') {
			// Identifica que o herói chegou à casa.
			localAtual = 'casa';
			mensagem = textos.casaEncontrada;
		} else if (terreno === 'castelo') {
			// Identifica que o herói chegou ao castelo.
			localAtual = 'castelo';
			mensagem = textos.casteloEncontrado;
		} else {
			// Em outras células, apenas continua a exploração.
			localAtual = null;
			mensagem = textos.explorando;
		}
	}

	// Exibe o resultado da interação com a casa ou o castelo.
	function investigarLocal(): void {
		if (localAtual === 'casa') {
			mensagem = textos.casaInvestigada;
		} else if (localAtual === 'castelo') {
			mensagem = textos.casteloInvestigado;
		}

		// Sai do local depois da interação.
		localAtual = null;
	}

	// Sai do local atual e informa ao jogador.
	function sairDoLocal(): void {
		localAtual = null;
		mensagem = textos.saiuLocal;
	}

	/* === CONTROLES DO TECLADO === */

	// Converte as teclas pressionadas em um movimento do herói.
	function onKeyDown(evento: KeyboardEvent): void {
		// Associa as setas e as teclas W, A, S e D às direções.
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

		// Descobre a direção da tecla pressionada, se houver.
		const direcao = teclas[evento.key];

		// Ignora teclas que não estão relacionadas ao movimento.
		if (!direcao) return;

		// Durante uma batalha, o teclado não move o herói.
		if (inimigoAtual) {
			evento.preventDefault();
			return;
		}

		// Não move o herói quando o jogo está encerrado.
		if (jogoEncerrado) return;

		// Evita o comportamento padrão do navegador e executa o movimento.
		evento.preventDefault();
		moverHeroi(direcao);
	}

	/* === COMBATE === */

	// Seleciona o inimigo e prepara a batalha.
	function iniciarBatalha(inimigo: Inimigo): void {
		inimigoAtual = inimigo;

		// Escolhe a mensagem conforme se o inimigo é um chefe.
		mensagem = inimigo.chefe ? textos.mensagemChefe : textos.mensagemInimigo;
	}

	// Faz o herói atacar o inimigo atual.
	function atacar(): void {
		// Só ataca durante uma batalha ativa e com o jogo em andamento.
		if (!inimigoAtual || jogoEncerrado) return;

		// Gera um dano aleatório entre 15 e 25.
		const dano = Math.floor(Math.random() * 11) + 15;

		// Atualiza a lista de inimigos com a vida do alvo reduzida.
		inimigos = inimigos.map((inimigo) => {
			// Mantém os outros inimigos intactos.
			if (inimigo.id !== inimigoAtual?.id) {
				return inimigo;
			}

			// Subtrai o dano sem deixar a vida negativa.
			return {
				...inimigo,
				hp: Math.max(0, inimigo.hp - dano)
			};
		});

		// Atualiza o inimigo usado na batalha com os novos valores.
		inimigoAtual = inimigos.find((inimigo) => inimigo.id === inimigoAtual?.id) ?? null;

		if (!inimigoAtual) return;

		// Se a vida chegou a zero, o inimigo foi derrotado.
		if (inimigoAtual.hp <= 0) {
			vencerBatalha();
			return;
		}

		// Monta a mensagem com o dano e o nome do inimigo.
		const mensagemAtaque = textos.danoCausado
			.replace('{dano}', String(dano))
			.replace('{inimigo}', inimigoAtual.nome);

		// Como o inimigo ainda está vivo, ele pode contra-atacar.
		receberContraAtaque(mensagemAtaque);
	}

	// Cura a vida do herói durante a batalha gastando magia.
	function curar(): void {
		// Só pode curar durante uma batalha ativa.
		if (!inimigoAtual || jogoEncerrado) return;

		// Não há magia suficiente para pagar o custo de 10 MP.
		if (heroi.mp < 10) {
			mensagem = textos.semMagia;
			return;
		}

		// Não é necessário curar quando a vida já está completa.
		if (heroi.hp === heroi.hpMax) {
			mensagem = textos.vidaCompleta;
			return;
		}

		// Recupera até 30 de vida, sem passar da vida máxima.
		const cura = Math.min(30, heroi.hpMax - heroi.hp);

		// Aplica o custo de magia e a quantidade de vida recuperada.
		heroi = {
			...heroi,
			mp: heroi.mp - 10,
			hp: heroi.hp + cura
		};

		// Monta a mensagem com a quantidade de vida recuperada.
		const mensagemCura = textos.curaRealizada.replace('{cura}', String(cura));

		// Depois de curar, o inimigo pode contra-atacar.
		receberContraAtaque(mensagemCura);
	}
	// Faz o inimigo atual causar dano ao herói após a ação do jogador.
	function receberContraAtaque(textoAnterior: string): void {
		if (!inimigoAtual) return;

		// Usa o valor de ataque do inimigo como dano causado.
		const dano = inimigoAtual.ataque;

		// Subtrai o dano sem deixar a vida do herói negativa.
		heroi = {
			...heroi,
			hp: Math.max(0, heroi.hp - dano)
		};

		// Se a vida zerou, mostra a derrota e encerra o jogo.
		if (heroi.hp <= 0) {
			mensagem = textos.derrotado;

			jogoEncerrado = true;
			return;
		}

		// Monta a mensagem com o nome do inimigo e o dano causado.
		const mensagemInimigo = textos.contraAtaque
			.replace('{inimigo}', inimigoAtual.nome)
			.replace('{dano}', String(dano));

		// Exibe a ação do jogador e a resposta do inimigo juntas.
		mensagem = `${textoAnterior} ${mensagemInimigo}`;
	}

	// Concede as recompensas e remove o inimigo derrotado do jogo.
	function vencerBatalha(): void {
		if (!inimigoAtual) return;

		// Guarda o inimigo para usar suas recompensas e informações.
		const inimigoDerrotado = inimigoAtual;

		// Adiciona a experiência e o ouro recebidos ao herói.
		heroi = {
			...heroi,
			xp: heroi.xp + inimigoDerrotado.xp,
			ouro: heroi.ouro + inimigoDerrotado.ouro
		};

		// Remove o inimigo derrotado da lista do mapa.
		inimigos = inimigos.filter((inimigo) => inimigo.id !== inimigoDerrotado.id);

		/* === OCUPA A POSIÇÃO DO INIMIGO === */

		if (destinoPendente) {
			// Move o herói para a célula que ele tentava alcançar.
			heroi = {
				...heroi,
				linha: destinoPendente.linha,
				coluna: destinoPendente.coluna
			};
		}

		// Guarda se o inimigo derrotado era o chefe.
		const eraChefe = inimigoDerrotado.chefe;

		// Encerra a batalha e limpa o destino pendente.
		inimigoAtual = null;
		destinoPendente = null;

		/* === EVOLUÇÃO DO HERÓI === */

		if (heroi.xp >= 20 && heroi.nivel === 1) {
			// No nível 1, 20 de XP fazem o herói evoluir para o nível 2.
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
			// Derrotar o chefe completa a aventura com vitória.
			vitoriaFinal = true;
			jogoEncerrado = true;

			mensagem = textos.vitoriaFinal;
		} else {
			// Inimigos comuns apenas exibem a mensagem de vitória.
			mensagem = textos.vitoriaInimigo
				.replace('{inimigo}', inimigoDerrotado.nome)
				.replace('{ouro}', String(inimigoDerrotado.ouro));
		}

		// Volta ao menu do mapa após a batalha.
		menuAtual = 'map';
	}

	// Encerra a batalha sem conceder recompensas.
	function fugir(): void {
		if (!inimigoAtual || jogoEncerrado) return;

		// Guarda o nome do inimigo para exibir na mensagem.
		const nome = inimigoAtual.nome;

		// Limpa o inimigo e o destino pendente da batalha.
		inimigoAtual = null;
		destinoPendente = null;

		// Informa ao jogador que ele fugiu do combate.
		mensagem = `Você fugiu do combate contra ${nome}. Tente outra rota!`;
	}

	/* === INVENTÁRIO === */

	// Usa uma poção para recuperar até 40 de vida.
	function usarPocao(): void {
		// Não usa poção sem poções, com vida cheia ou com o jogo encerrado.
		if (heroi.pocoes <= 0 || heroi.hp >= heroi.hpMax || jogoEncerrado) {
			return;
		}

		// Consome uma poção e limita a cura à vida máxima.
		heroi = {
			...heroi,
			pocoes: heroi.pocoes - 1,
			hp: Math.min(heroi.hpMax, heroi.hp + 40)
		};

		// Confirma o uso da poção ao jogador.
		mensagem = 'Você usou uma poção de vida!';
	}

	/* === MENU DA AVENTURA === */

	// Troca o menu atualmente selecionado.
	function mostrarMenu(acao: AcaoMenu): void {
		menuAtual = acao;
	}

	// Calcula o texto do menu conforme a opção e o estado do jogo.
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

<!-- Escuta as teclas pressionadas em qualquer parte da página. -->
<svelte:window on:keydown={onKeyDown} />

<!-- Container principal da página do jogo. -->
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

			<!-- Mostra a vida e a magia atual do herói. -->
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
			<!-- Mostra a interação quando o herói está em uma casa ou castelo. -->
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
					<!-- Percorre cada linha e cada coluna do mapa. -->
					{#each mapaInicial as linha, i}
						{#each linha as terreno, j}
							<!-- Marca a célula com herói, inimigo ou baú, se houver. -->
							<div
								class="tile-mapa"
								class:tile-heroi={heroi.linha === i && heroi.coluna === j}
								class:tile-inimigo={obterInimigo(i, j) !== undefined}
								class:tile-bau={obterBauTesouro(i, j) !== undefined}
								role="gridcell"
								title={descricaoDaCelula(terreno, i, j)}
								aria-label={descricaoDaCelula(terreno, i, j)}
							>
								<!-- A imagem segue a prioridade: herói, inimigo e depois baú. -->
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
			<!-- Explica o significado dos símbolos usados no mapa. -->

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
			<!-- Área que exibe as mensagens e resultados das ações do jogador. -->

			<div class="mensagem-aventura" role="status" aria-live="polite">
				{mensagem}
			</div>

			<!-- CONTROLES DE MOVIMENTAÇÃO -->
			<!-- Os botões chamam a mesma função de movimento do teclado. -->

			<div class="controles">
				<!-- Os botões são desativados durante batalhas ou com o jogo encerrado. -->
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

			<!-- Cada botão abre uma seção do painel de aventura. -->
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

			<!-- Exibe o conteúdo correspondente ao menu selecionado. -->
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

					<!-- Usa uma poção quando for possível. -->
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

			<!-- Reinicia a aventura depois da confirmação do jogador. -->
			<button type="button" class="botao-reiniciar" on:click={reiniciarAventura}>
				↻ {textos.reiniciar}
			</button>

			<!-- Volta para a página inicial. -->
			<a class="botao-menu-inicial" href="/">
				{textos.menuInicial}
			</a>
		</aside>
	</main>

	<!-- JANELA DE BATALHA: FORA DO MAIN -->
	<!-- A batalha aparece somente quando há um inimigo atual. -->

	{#if inimigoAtual}
		<!-- Mostra os dados do inimigo e as ações disponíveis no combate. -->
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

				<!-- Botões para atacar, curar ou fugir da batalha. -->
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
