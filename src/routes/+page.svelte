<script lang="ts">
	import CopyBlock from '#lib/components/CopyBlock.svelte';
	import CopyCommand from '#lib/components/CopyCommand.svelte';
	import DownloadButton from '#lib/components/DownloadButton.svelte';
	import Terminal from '#lib/components/Terminal.svelte';

	const features = [
		{
			title: 'Bring your own model',
			body: 'OpenAI-compatible, Anthropic, Google, Bedrock, Ollama and more, configured in one connections.kdl and switchable on the fly with /model. /scan-providers registers every provider whose API key is already in your environment.'
		},
		{
			title: 'Code Mode',
			body: 'One tool that runs a Rhai script, and the script calls the others: dependent calls become one round trip, intermediate results never reach the context.'
		},
		{
			title: 'Subagents',
			body: 'One generic subagent tool: the agent writes the brief under a short title, spawns as many as the task needs, and each conversation opens in a right-hand drawer. Subagents work in your tree, or fork their own git worktree.'
		},
		{
			title: 'Goal mode',
			body: '/goal gives the conversation a long-running objective. The agent keeps working across turns — a stop hook blocks an early exit — until it verifies the deliverables and closes the goal.'
		},
		{
			title: 'Worktree isolation',
			body: 'Run an agent in a linked git worktree with --worktree <name>, or open one in a tab with /worktree <name>. /worktree apply brings its changes back to the main checkout.'
		},
		{
			title: 'Tabs & side questions',
			body: 'A tab is a separate agent: its own workspace, conversation and composer. /newtab [path] opens one, Alt+←/→ switch, Ctrl+1…9 jump. /btw asks a side question in a detached fork that is never saved.'
		},
		{
			title: 'Sessions & forking',
			body: 'Every session is a tree. Inspect it with /tree, roll back with /undo, replay a turn, undo the newest compaction, and export or import the whole thing as JSON.'
		},
		{
			title: 'Skills & custom commands',
			body: 'Reusable skills in .agents/skills invoked as /skill:<name>, plus your own slash commands — a command.md prompt template in .shuvarie/commands/<name>/.'
		},
		{
			title: 'Scenes & themes',
			body: 'Built-in Advisor, Reviewer and Orchestrator scenes, parallel tool calls by default, and six theme families including Sha-Chi — following your terminal’s colour scheme live.'
		},
		{
			title: 'Attachments',
			body: '/attach fuzzy-finds a PDF, office document, spreadsheet, EPUB or image to send with the prompt — as a chip on the pending strip, never as text. /manage-attachments reorders and prunes them.'
		},
		{
			title: 'Permissions & trust',
			body: 'A workspace trust prompt on first run, plus a granular allow / deny / ask policy for paths, shells and tools — optionally backed by decision models.'
		},
		{
			title: 'Settings & keybindings',
			body: '/settings edits the global and local config layers in one overlay. Every main-screen shortcut can be rebound under a keys { … } section — or unbound outright.'
		},
		{
			title: 'Headless mode',
			body: 'shuvarie run "…" drives the agent without the TUI, streaming the reply to stdout and the tool log to stderr — same config, permissions and sessions.'
		}
	];

	const docs = [
		{
			href: '/docs/install',
			label: 'Install',
			body: 'The one-line installer, AUR, Nix or Cargo, then the first-run flow: provider setup and workspace trust.'
		},
		{
			href: '/docs/usage',
			label: 'Usage',
			body: 'The prompt, slash commands, keybindings, sessions, tabs, worktrees, goal mode and trust.'
		},
		{
			href: '/docs/configuration',
			label: 'Configuration',
			body: 'Every KDL file: providers, scenes, code mode, permissions, themes and key bindings.'
		}
	];
</script>

<svelte:head>
	<title>Shuvarie — an AI coding agent for chivalrous people</title>
	<meta
		name="description"
		content="Shuvarie (シュヴァリエ) is a terminal-native AI coding agent: agentic edits, a forkable session tree, code mode, subagents, worktrees, goal mode, skills, scenes and granular permissions. Written in Rust."
	/>
</svelte:head>

<!-- ------------------------------------------------------------------ hero -->
<section class="border-b border-line">
	<div class="mx-auto w-full max-w-7xl px-5 pt-14 pb-16 sm:px-8 lg:pt-20 lg:pb-20">
		<div
			class="fade-in grid gap-12 lg:grid-cols-[minmax(0,0.84fr)_minmax(0,1.16fr)] lg:items-center lg:gap-10"
		>
			<div>
				<p class="flex flex-wrap items-center gap-2 font-mono text-2xs tracking-[0.14em] uppercase">
					<span class="text-gold">⚔️ シュヴァリエ</span>
					<span class="text-line-bright">/</span>
					<span class="text-fog-dim">Shuvarie</span>
				</p>

				<h1
					class="mt-5 text-[2.5rem] leading-[1.06] font-semibold tracking-tight text-balance text-chalk sm:text-[3.25rem] lg:text-[3.5rem]"
				>
					The AI coding agent<br />
					for <span class="text-gold">chivalrous people</span>.
				</h1>

				<p class="mt-5 max-w-md text-[16px] leading-relaxed text-fog">
					Shuvarie lives in your terminal. It reads your code, edits files, runs tools and
					keeps a forkable history of every decision — all under explicit, granular permissions
					you control.
				</p>

				<CopyBlock
					class="mt-7 max-w-md"
					label="install"
					code="curl -fsSL https://shuvarie.org/install.sh | sh"
					note="linux x86_64 / aarch64 · macos x86_64 / arm64"
				/>

				<div class="mt-5 flex flex-wrap items-center gap-3">
					<DownloadButton class="w-full sm:w-auto" />

					<a
						href="/docs"
						class="inline-flex h-11 items-center gap-2 border border-line-bright px-4 text-sm text-chalk transition-colors hover:border-gold/40 hover:bg-panel"
					>
						read the docs
					</a>
				</div>
			</div>

			<!-- The recording is 116 columns wide and angled toward the copy. -->
			<div class="hero-demo min-w-0">
				<div class="hero-demo-panel min-w-0">
					<Terminal />
				</div>
			</div>
		</div>
	</div>
</section>

<!-- -------------------------------------------------------------- features -->
<section class="border-b border-line">
	<div class="mx-auto w-full max-w-6xl px-5 py-16 sm:px-8 lg:py-20">
		<div class="flex flex-col gap-3 sm:flex-row sm:items-end sm:justify-between">
			<div>
				<p class="font-mono text-2xs tracking-[0.14em] text-gold/80 uppercase">// features</p>
				<h2 class="mt-2 text-2xl font-semibold tracking-tight text-chalk sm:text-3xl">
					A toolkit that keeps its oaths
				</h2>
			</div>
			<p class="max-w-sm text-sm leading-relaxed text-fog">
				Everything the agent touches passes a permission ward first. Nothing is reverted behind
				your back — only fate is re-chosen.
			</p>
		</div>

		<div class="mt-10 grid gap-px border border-line bg-line sm:grid-cols-2 lg:grid-cols-3">
			{#each features as feature, i (feature.title)}
				<div class="group bg-void p-5 transition-colors hover:bg-panel">
					<div class="flex items-baseline gap-3">
						<span class="font-mono text-2xs text-gold/60">{String(i + 1).padStart(2, '0')}</span>
						<h3 class="text-[16px] font-medium tracking-tight text-chalk">
							{feature.title}
						</h3>
					</div>
					<p class="mt-2.5 pl-8 text-[14px] leading-relaxed text-fog">{feature.body}</p>
				</div>
			{/each}
		</div>
	</div>
</section>

<!-- -------------------------------------------------------------- codemode -->
<section class="border-b border-line bg-ink">
	<div class="mx-auto w-full max-w-6xl px-5 py-16 sm:px-8 lg:py-20">
		<div class="grid items-center gap-10 lg:grid-cols-2 lg:gap-14">
			<div>
				<p class="font-mono text-2xs tracking-[0.14em] text-gold/80 uppercase">// spotlight</p>
				<h2 class="mt-2 text-2xl font-semibold tracking-tight text-chalk sm:text-3xl">
					Code Mode: one tool, a script, every other tool
				</h2>
				<p class="mt-4 max-w-md text-[15px] leading-relaxed text-fog">
					Instead of emitting N tool calls and reading N results, the model writes a Rhai
					script and the script calls the tools. It is the difference between a search that
					costs one round trip and one that costs six.
				</p>

				<ul class="mt-5 space-y-2.5 text-[15px] text-fog">
					<li class="flex gap-2.5">
						<span class="font-mono text-gold">▸</span><span>One round trip for a whole chain of lookups.</span>
					</li>
					<li class="flex gap-2.5">
						<span class="font-mono text-gold">▸</span
						><span>Intermediate output is filtered in the script, not the context.</span>
					</li>
					<li class="flex gap-2.5">
						<span class="font-mono text-gold">▸</span
						><span>On by default; timeouts, call caps and inline budgets in shuvarie.kdl.</span>
					</li>
					<li class="flex gap-2.5">
						<span class="font-mono text-gold">▸</span
						><span>/codemode switches the offer, the roster and state keeping mid-session.</span>
					</li>
				</ul>

				<a
					href="/docs/configuration/codemode"
					class="mt-7 inline-flex items-center gap-2 text-[15px] text-gold-soft hover:text-gold"
				>
					read the Code Mode docs <span>→</span>
				</a>
			</div>

			<div class="panel overflow-hidden">
				<div
					class="flex items-center gap-2 border-b border-line px-3 py-1.5 font-mono text-2xs text-fog-dim"
				>
					<span class="text-gold-soft">codemode</span>
					<span class="opacity-40">·</span>
					<span>script.rhai</span>
					<span class="ml-auto">run by the model, once</span>
				</div>
				<pre
					class="overflow-x-auto p-4 font-mono text-[11.5px] leading-relaxed"><code><span
							class="text-fog-dim">// one call, many tools — results stay in the script</span>
<span class="text-gold">let</span> hits = tools::grep(<span class="text-fog">&#123;#</span> pattern: <span class="text-jade">"fn export"</span>, path: <span class="text-jade">"src"</span> <span class="text-fog">&#125;</span>);

<span class="text-gold">let</span> sources = hits.map(<span class="text-fog">|h|</span> tools::read_file(<span class="text-fog">&#123;#</span> path: h.path <span class="text-fog">&#125;</span>));

<span class="text-gold">let</span> offenders = sources.filter(<span class="text-fog">|s|</span> !s.contains(<span class="text-jade">"dry_run"</span>));

<span class="text-gold">text</span>(<span class="text-jade">`$&#123;offenders.len&#125; call sites miss dry-run`</span>);</code></pre>
				<div
					class="flex items-center gap-3 border-t border-line px-4 py-2 font-mono text-2xs text-fog-dim"
				>
					<span class="text-jade">✓</span>
					<span>3 tools · 0 context tokens spent on the middle steps</span>
				</div>
			</div>
		</div>
	</div>
</section>

<!-- ------------------------------------------------------------------ docs -->
<section class="border-b border-line">
	<div class="mx-auto w-full max-w-6xl px-5 py-16 sm:px-8 lg:py-20">
		<div class="flex flex-col gap-3 sm:flex-row sm:items-end sm:justify-between">
			<div>
				<p class="font-mono text-2xs tracking-[0.14em] text-gold/80 uppercase">// manual</p>
				<h2 class="mt-2 text-2xl font-semibold tracking-tight text-chalk sm:text-3xl">
					Read it like a spec sheet
				</h2>
			</div>
			<a href="/docs" class="text-[15px] text-gold-soft hover:text-gold">/docs →</a>
		</div>

		<div class="mt-10 grid gap-4 sm:grid-cols-3">
			{#each docs as doc (doc.href)}
				<a
					href={doc.href}
					class="group border border-line p-5 transition-colors hover:bg-panel"
				>
					<div class="flex items-center justify-between text-[16px] text-chalk">
						<span>{doc.label}</span>
						<span
							class="text-fog-dim transition-transform group-hover:translate-x-0.5 group-hover:text-gold"
							>→</span
						>
					</div>
					<p class="mt-2 text-[14px] leading-relaxed text-fog">{doc.body}</p>
				</a>
			{/each}
		</div>
	</div>
</section>

<!-- --------------------------------------------------------------- install -->
<section>
	<div class="mx-auto grid w-full max-w-6xl gap-10 px-5 py-16 sm:px-8 lg:grid-cols-2 lg:py-20">
		<div>
			<p class="font-mono text-2xs tracking-[0.14em] text-gold/80 uppercase">// install</p>
			<h2 class="mt-2 text-2xl font-semibold tracking-tight text-chalk sm:text-3xl">
				Summon it in millis
			</h2>
			<p class="mt-4 max-w-md text-[15px] leading-relaxed text-fog">
				A single binary. The installer one-liner above is the shortest path; the package managers
				here work just as well. Then pick a provider on first launch — a local Ollama needs no key,
				and /scan-providers will find any keys already exported in your shell — and answer the
				workspace trust prompt.
			</p>
			<p class="mt-3 max-w-md font-mono text-2xs leading-relaxed text-fog-dim">
				<span class="border border-line bg-panel-2 px-1.5 py-0.5 text-gold-soft">shuvarie update</span>
				re-runs the same download, checksum check and in-place swap.
			</p>
			<div
				class="mt-6 flex flex-wrap gap-x-6 gap-y-2 font-mono text-2xs tracking-[0.12em] text-fog-dim uppercase"
			>
				<span>x86_64-linux</span>
				<span>aarch64-linux</span>
				<span>x86_64-darwin</span>
				<span>aarch64-darwin</span>
			</div>
		</div>

		<div class="space-y-2">
			<CopyCommand label="aur" command="yay -S shuvarie-bin" />
			<CopyCommand label="try" command="nix run github:shuvarie/shuvarie" />
			<CopyCommand label="keep" command="nix profile install github:shuvarie/shuvarie" />
			<CopyCommand label="cargo" command="cargo install --path ." />
			<a
				href="/docs/install"
				class="mt-4 inline-flex items-center gap-2 text-[15px] text-gold-soft hover:text-gold"
			>
				full install guide <span>→</span>
			</a>
		</div>
	</div>
</section>
