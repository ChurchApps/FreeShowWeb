<script lang="ts">
	import { onMount } from "svelte"
	import { fade, slide } from "svelte/transition"

	const id = "impact-2026"

	// until Dec 15, 10am Central
	const enableBannerUntil = new Date("2026-12-15T10:00:00-06:00")
	const enableBanner = new Date() < enableBannerUntil

	let timeLeft = 0
	function formatTimeLeft(ms: number) {
		const totalSeconds = Math.floor(ms / 1000)
		const days = Math.floor(totalSeconds / (3600 * 24))
		const hours = Math.floor((totalSeconds % (3600 * 24)) / 3600)
		const minutes = Math.floor((totalSeconds % 3600) / 60)
		const seconds = totalSeconds % 60

		return `${days}d ${hours}h ${minutes}m ${seconds.toString().padStart(2, "0")}s`
	}

	let showBanner = false
	let enableSubmitForm = false
	let hasSubmitted = false
	let errorMsg = ""

	onMount(() => {
		if (!enableBanner) return

		try {
			const isClosed = localStorage.getItem("banner-closed-" + id) === "1"
			if (isClosed) return
		} catch {}

		try {
			hasSubmitted = localStorage.getItem("banner-submitted-" + id) === "1"
		} catch {}

		setInterval(() => {
			const now = new Date()
			timeLeft = enableBannerUntil.getTime() - now.getTime()
			if (timeLeft < 0) timeLeft = 0
		}, 1000)

		// show after 2 seconds of page load
		setTimeout(() => (showBanner = true), 2000)
	})

	function handleScroll() {
		if (!enableBanner) return

		if (enableSubmitForm || hasSubmitted) {
			showBanner = true
			return
		}

		const y = window.scrollY
		const maxScroll = document.body.scrollHeight - window.innerHeight
		if (maxScroll <= 0) return

		const scrollPercentage = y / maxScroll
		showBanner = scrollPercentage < 0.5
	}

	function closeBanner() {
		if (enableSubmitForm) {
			enableSubmitForm = false
			errorMsg = ""
			return
		}

		// const id = e.target?.closest(".banner")?.id
		showBanner = false

		try {
			localStorage.setItem("banner-closed-" + id, "1")
		} catch {}
	}

	let isSubmitting = false
	function formSubmit(e: any) {
		e.preventDefault()

		const form = e.target
		isSubmitting = true
		errorMsg = ""

		fetch(form.action, { method: "POST", body: new FormData(form), headers: { "X-Requested-With": "XMLHttpRequest" }, redirect: "manual" })
			.then(() => {
				enableSubmitForm = false
				hasSubmitted = true

				try {
					localStorage.setItem("banner-submitted-" + id, "1")
				} catch {}
			})
			.catch((err) => {
				errorMsg = "Something went wrong, please try again."
				console.error("Could not submit form:", err)
			})
			.finally(() => {
				isSubmitting = false
			})
	}
</script>

<svelte:window on:scroll={handleScroll} />

{#if enableBanner && showBanner}
	<section {id} class="banner" style="height: {enableSubmitForm ? 250 : 60}px;" transition:slide={{ duration: 300 }}>
		<div class="info">
			<div class="content">
				<a href="https://churchapps.org" target="_blank" rel="noopener noreferrer">
					<img src="/churchapps-tiny.webp" alt="ChurchApps Logo" style="width: 120px;height: auto;" draggable="false" />
				</a>

				<p><span class="white">🎉</span> <strong>2026 Impact Meeting</strong> — Tue, Dec 15 at 10am Central, live online.</p>

				{#if hasSubmitted}
					<p style="color: #9be89b;font-weight: bold;">You're all set! See you Dec 15.</p>
				{/if}

				{#if timeLeft}
					<p style="color: #f15821;font-weight: bold;">{formatTimeLeft(timeLeft)}</p>
				{/if}

				{#if !enableSubmitForm && !hasSubmitted}
					<button class="submit" on:click={() => (enableSubmitForm = true)}>Reserve My Spot</button>
				{/if}
			</div>

			<button class="close" title="Close" on:click={closeBanner}>{enableSubmitForm ? "-" : "×"}</button>
		</div>

		{#if enableSubmitForm}
			<form
				id="impactForm"
				action="https://mautic.churchapps.org/form/submit?formId=25"
				method="post"
				style="display: flex;flex-direction: column;justify-content: center;align-items: center;gap: 6px;height: 100%;"
				on:submit={formSubmit}
				transition:fade={{ duration: 100 }}
			>
				{#if errorMsg}<div id="impactFormMsg" style="font-size:0.8em;color:#ffb4b4;">{errorMsg}</div>{/if}

				<input type="text" name="mauticform[first_name]" placeholder="First Name" required />
				<input type="text" name="mauticform[last_name]" placeholder="Last Name" required />
				<input type="email" name="mauticform[email]" placeholder="Email" required />

				<button class="submit" type="submit" disabled={isSubmitting}>Reserve My Spot</button>

				<input type="hidden" name="mauticform[formId]" value="25" />
				<input type="hidden" name="mauticform[formName]" value="2026impactmeetingregistration" />
			</form>
		{/if}
	</section>
{/if}

<style>
	.banner {
		position: fixed;
		bottom: 0;
		left: 0;
		width: 100%;
		height: 60px;

		display: flex;
		flex-direction: column;
		align-items: center;

		padding: 10px;
		font-size: 0.95em;
		color: white;
		background-color: #09152b;
		box-shadow: 0 -2px 8px rgb(0 0 0 / 0.3);

		z-index: 10;

		transition: height 0.3s;
	}

	.info {
		display: flex;
		height: 40px;
	}

	.content {
		display: flex;
		align-items: center;
		gap: 15px;
	}

	.white {
		filter: brightness(0) invert(1);
	}

	button {
		color: white;
		background: none;

		border: none;
		text-decoration: none;

		cursor: pointer;
		transition: background-color 0.2s;
	}
	button:hover {
		background-color: rgba(255, 255, 255, 0.1);
	}

	button.close {
		position: absolute;
		right: 15px;
		top: 30px;
		transform: translateY(-50%);

		min-width: 30px;
		min-height: 30px;
		border-radius: 50%;

		font-size: 1.2em;
		opacity: 0.6;
	}

	button.submit {
		background-color: #f15821;

		font-size: 14px;
		font-weight: bold;

		padding: 9px 20px;
		border-radius: 50px;
	}
	button.submit:hover:not(:disabled) {
		background-color: #da4e1b;
	}
	button.submit:disabled {
		opacity: 0.5;
		cursor: default;
	}

	input {
		padding: 9px 15px;
		border-radius: 4px;
		border: none;
		max-width: 220px;
	}

	@media screen and (max-width: 768px) {
		.banner {
			height: auto !important;
		}
		.banner .info {
			height: auto;
		}
		.banner .info .content {
			flex-direction: column;
		}
	}
</style>
