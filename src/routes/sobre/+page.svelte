<script lang="ts">
	import { onMount } from 'svelte';

	let idioma: 'en' | 'pt' = 'en';

	const textos = {
		en: {
			titulo: 'THE JOURNEY',
			subtitulo: 'The Kingdom of Alefgard',
			historia: '📜 THE STORY',
			historia1:
				'The Kingdom of Alefgard, once a prosperous land full of life, was taken over by dark forces that spread creatures and dangers across the entire realm.',
			historia2:
				'Now, a young adventurer sets out on a journey to cross unknown lands, face his enemies and uncover the secrets behind the threat that seized Alefgard.',
			destaque: 'The fate of the kingdom is in your hands.',
			jornada: '⚔️ YOUR JOURNEY',
			jornada1:
				'Explore the Kingdom of Alefgard, discover new paths, face dangerous creatures and press on with your adventure.',
			jornada2:
				'Every step may reveal a new challenge. Get ready for a journey full of discoveries, dangers and adventures.',
			jogo: '🎮 ABOUT THE GAME',
			jogo1:
				'The Journey — The Kingdom of Alefgard is an adventure RPG, designed to provide a simple and fun experience of exploration and combat.',
			jogo2:
				'The project was built with web technologies, allowing the game to run directly in the browser.',
			colaboradores: '👥 CONTRIBUTORS',
			voltar: '← Back to menu'
		},

		pt: {
			titulo: 'A JORNADA',
			subtitulo: 'O Reino de Alefgard',
			historia: '📜 A HISTÓRIA',
			historia1:
				'O Reino de Alefgard, antes uma terra próspera e cheia de vida, foi tomado por forças sombrias que espalharam criaturas e perigos por todo o território.',
			historia2:
				'Agora, um jovem aventureiro parte em uma jornada para atravessar terras desconhecidas, enfrentar seus inimigos e descobrir os segredos por trás da ameaça que tomou Alefgard.',
			destaque: 'O destino do reino está em suas mãos.',
			jornada: '⚔️ SUA JORNADA',
			jornada1:
				'Explore o Reino de Alefgard, descubra novos caminhos, enfrente criaturas perigosas e continue sua aventura.',
			jornada2:
				'Cada passo pode revelar um novo desafio. Prepare-se para uma jornada cheia de descobertas, perigos e aventuras.',
			jogo: '🎮 SOBRE O JOGO',
			jogo1:
				'A Jornada — O Reino de Alefgard é um RPG de aventura, desenvolvido para proporcionar uma experiência simples e divertida de exploração e combate.',
			jogo2:
				'O projeto foi construído com tecnologias web, permitindo que o jogo seja executado diretamente no navegador.',
			colaboradores: '👥 COLABORADORES',
			voltar: '← Voltar ao menu'
		}
	};

	$: texto = textos[idioma];

	onMount(() => {
		const idiomaSalvo = localStorage.getItem('idioma-jogo');

		if (idiomaSalvo === 'en' || idiomaSalvo === 'pt') {
			idioma = idiomaSalvo;
		}
	});

	const colaboradores = [
		'Carlos José do Nascimento Cruz',
		'Flávia Botelho dos Santos Silva',
		'Geany Floro de Santana',
		'Loren Ellen de Souza Tavares',
		'Samara Suzan Silva Carneiro'
	];
</script>

<svelte:head>
	<title>{texto.titulo} — THE LAST HERO</title>
</svelte:head>

<div class="fundo-claro">
	<h1 class="grupo">{texto.titulo}</h1>

	<h2 class="grupo subtitulo">{texto.subtitulo}</h2>

	<section class="sobre">
		<h2>{texto.historia}</h2>

		<p>{texto.historia1}</p>

		<p>{texto.historia2}</p>

		<p class="destaque">{texto.destaque}</p>
	</section>

	<section class="sobre">
		<h2>{texto.jornada}</h2>

		<p>{texto.jornada1}</p>

		<p>{texto.jornada2}</p>
	</section>

	<section class="sobre">
		<h2>{texto.jogo}</h2>

		<p>{texto.jogo1}</p>

		<p>{texto.jogo2}</p>
	</section>

	<section class="sobre equipe">
		<h2>{texto.colaboradores}</h2>

		<ul>
			{#each colaboradores as nome}
				<li>{nome}</li>
			{/each}
		</ul>
	</section>

	<a class="menu" href="/">
		{texto.voltar}
	</a>
</div>
