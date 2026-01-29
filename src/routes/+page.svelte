<script lang="ts">
	import welcomeFallback from '$lib/images/svelte-welcome.png';
	import welcome from '$lib/images/svelte-welcome.webp';

	import Counter from './Counter.svelte';
	import { writable } from 'svelte/store';
	import Book from '$lib/components/Book.svelte';
	import Purchase from '$lib/components/Purchase.svelte';

	let title = '';
	let price = 0;
	let description = '';

	const books = writable([]);
	let purchasedBooks = [];

	function addBook() {
		books.update(currentBooks => [
			...currentBooks,
			{ title, price, description }
		]);

		title = '';
		price = 0;
		description = '';
	}

	function purchaseBook(event) {
		const newBook = event.detail;

		const exists = purchasedBooks.some(
			book => book.title === newBook.title
		);

		if (!exists) {
			purchasedBooks = [...purchasedBooks, newBook];
		}
	}
</script>

<svelte:head>
	<title>Home</title>
	<meta name="description" content="Svelte demo app" />
</svelte:head>

<section>
	<h1>
		<span class="welcome">
			<picture>
				<source srcset={welcome} type="image/webp" />
				<img src={welcomeFallback} alt="Welcome" />
			</picture>
		</span>
		to your new<br />SvelteKit app
	</h1>

	<h2>
		try editing <strong>src/routes/+page.svelte</strong>
	</h2>

	<Counter />
</section>

<h1>SvelteKit Bookstore</h1>

<form on:submit|preventDefault={addBook}>
	<div>
		<label for="title">Title</label>
		<input type="text" id="title" bind:value={title} required />
	</div>

	<div>
		<label for="price">Price</label>
		<input type="number" id="price" bind:value={price} min="0" step="0.01" required />
	</div>

	<div>
		<label for="description">Description</label>
		<textarea id="description" rows="3" bind:value={description} required></textarea>
	</div>

	<button type="submit">Add Book</button>
</form>

<div class="books-container">
	{#if $books.length === 0}
		<p class="no-books-message">No books in stock.</p>
	{:else}
		{#each $books as book (book.title)}
			<Book
				bookTitle={book.title}
				bookPrice={book.price}
				bookDescription={book.description}
				on:addtocart={purchaseBook}
			/>
		{/each}
	{/if}
</div>

<Purchase {purchasedBooks} />

<style>
	section {
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: center;
		flex: 0.6;
	}

	h1 {
		width: 100%;
		color: purple;
		text-align: center;
	}

	.welcome {
		display: block;
		position: relative;
		width: 100%;
		height: 0;
		padding: 0 0 calc(100% * 495 / 2048) 0;
	}

	.welcome img {
		position: absolute;
		width: 100%;
		height: 100%;
		top: 0;
		display: block;
	}

	form {
		margin: auto;
		width: 30rem;
		padding: 1rem;
		border: 1px solid #ccc;
		border-radius: 5px;
	}

	label,
	input,
	textarea {
		width: 100%;
		margin-bottom: 0.5rem;
	}

	button {
		width: 100%;
		padding: 0.5rem;
		background-color: purple;
		color: white;
		border: none;
		border-radius: 3px;
		cursor: pointer;
	}

	.books-container {
		margin-top: 2rem;
		width: 30rem;
		margin-left: auto;
		margin-right: auto;
	}

	.no-books-message {
		text-align: center;
	}
</style>
