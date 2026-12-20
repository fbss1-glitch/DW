<script lang="ts"> // inicia usando typescript.
	import { goto } from '$app/navigation';// importa a função goto do SvelteKit,
	// usada para navegar entre páginas. No jogo, ela é chamada quando o heroi  chega no objetivo.

	// um "molde" para guardar uma posição no mapa
	class Coordenada {
		linha!: number;
		coluna!: number;
	}

	// representa estado do jogo, contendo o mapa e a locação do personagem e do objetivo
	class EstadoJogo {
		posicaoPersonagem!: Coordenada;
		posicaoObjetivo!: Coordenada;
		mapa!: number[][];
	}

	// aonde o heroi começa jogo
	function inicializarJogo(): EstadoJogo {
		let personagem: Coordenada = new Coordenada();
		personagem.linha = 9;
		personagem.coluna = 2;

		let objetivo: Coordenada = new Coordenada();
		objetivo.linha = 0;
		objetivo.coluna = 2; // aonde ele tem q terminar pra vencer

		let mapa: number[][] = [
			[1, 0, 0, 0, 1, 0, 0, 0, 0, 0],
			[1, 0, 0, 0, 1, 0, 0, 0, 0, 0],
			[1, 0, 0, 0, 1, 0, 0, 0, 0, 0],
			[1, 0, 0, 0, 1, 1, 1, 1, 1, 1],
			[1, 0, 0, 0, 0, 0, 0, 0, 0, 0],
			[1, 0, 0, 0, 0, 0, 0, 0, 0, 0],
			[1, 0, 0, 0, 0, 0, 0, 0, 0, 0],
			[1, 0, 0, 0, 1, 1, 1, 1, 1, 1],
			[1, 0, 0, 0, 1, 0, 0, 0, 0, 0],
			[1, 0, 0, 0, 1, 0, 0, 0, 0, 0]
		];
//
		let estado: EstadoJogo = new EstadoJogo();
		estado.posicaoPersonagem = personagem;
		estado.posicaoObjetivo = objetivo;
		estado.mapa = mapa;

		return estado;
	}

	// detecta quando o personagem faz um movimento inválido
	function houveColisao(posicao: Coordenada, jogo: EstadoJogo): boolean {// nao deixa o heroi sair do mapa
		return (
			posicao.linha < 0 ||//a linha está fora do mapa
			posicao.coluna < 0 || // mesma coisa aqui so q com coluna
			posicao.linha >= jogo.mapa.length ||
			posicao.coluna >= jogo.mapa[0].length ||
			jogo.mapa[posicao.linha][posicao.coluna] == 1
		);//true= invalido false=valido para colisao
	}

	// para o heroi se mover de acordo com o teclado
	function onKeyDown(evento: KeyboardEvent): void {
		let novaPosicao = new Coordenada();
		novaPosicao.linha = jogo.posicaoPersonagem.linha;
		novaPosicao.coluna = jogo.posicaoPersonagem.coluna;

		switch (evento.keyCode) {//o switch verifica qual tecla foi usada e move o heroi
			case 38: // up
				novaPosicao.linha--;
				break;
			case 40: // down
				novaPosicao.linha++;
				break;
			case 37: // left
				novaPosicao.coluna--;
				break;
			case 39: // right
				novaPosicao.coluna++;
				break;
		}

		if (// verifica se o heroi chegou no objetivo
			novaPosicao.linha == jogo.posicaoObjetivo.linha &&
			novaPosicao.coluna == jogo.posicaoObjetivo.coluna
		) {
			goto('/');// leva para o menu
		}

		if (!houveColisao(novaPosicao, jogo)) {// ve se a posiçao é invalida ou nao
			jogo.posicaoPersonagem = novaPosicao;
		}
	}

	//inicia o jogo
	let jogo: EstadoJogo = inicializarJogo();
</script>
<!--  interface do jogo, mostra o mapa, o heroi e o objetivo(castelo)-->
<h1>Movimente o personagem (quadrado cinza) até o objetivo (quadrado roxo)</h1>

<table>
	{#each jogo.mapa as linha, i}<!-- linha -->
		<tr>
			{#each linha as celula, j}<!-- coluna -->
				{#if i == jogo.posicaoPersonagem.linha && j == jogo.posicaoPersonagem.coluna}
					<td class="celula-personagem"><img src="/images/person.png" alt="" /></td><!-- mostra o heroi -->
				{:else if i == jogo.posicaoObjetivo.linha && j == jogo.posicaoObjetivo.coluna}
					<td class="celula objetivo"></td>
				{:else if celula == 0}<!--caminho livre-->
					<td class="celula"></td>
				{:else}
					<td class="celula bloco"></td><!-- parede ou obstaculo -->
				{/if}
			{/each}
		</tr>
	{/each}
</table>

<br />

<!-- voltar ao menu -->
<a class="menu" href="/">Back to menu</a>

<!-- link para voltar -->
<svelte:window on:keydown|preventDefault={onKeyDown} />