# Troubleshooting

Common failure modes and how to recover, symptom first. If none of these fit,
open a bug with the command you ran, the provider and model, and the last ~20
lines of output.

For provider and key setup, see [PROVIDERS.md](providers.md). For output-budget
tuning (the `CS_BUDGET_*` environment variables referenced below), see the
budgets section of [PROVIDERS.md](providers.md).

---

## "Ollama not running" or a connection error

**Symptom:** the scan stops early with a message about Ollama being unreachable.

**The message ends by saying which of five things is true**, and its first
next step is the fix for that one:

1. **Ollama is not installed on this machine** ("Ollama is not installed on
   this machine: download it from https://ollama.com/download, open it, and run
   this again"). Install it, or point `--ollama-host` at an Ollama server that
   is running. The first-run setup says so beside its Local choice.
2. **Ollama is installed and not running** ("Open the Ollama app, or run:
   ollama serve"). Open the Ollama app (it stays in the menu bar on macOS and the
   system tray on Windows), or run `ollama serve` in a terminal. Confirm with
   `curl http://localhost:11434/api/tags` (should return JSON). In the window,
   Settings says whether Ollama is running, installed and stopped, or not
   installed.
3. **The address is another machine's server**: start it on that machine;
   `ollama serve` here would start a different one.
4. **The address is this machine, at a port other than Ollama's own**
   (`--ollama-host http://127.0.0.1:11500`): start the Ollama server at that
   address, or point `--ollama-host` at one that is running. No `ollama`
   command is suggested, because `ollama serve` and `ollama pull` reach the
   default address, not this one.
5. **The run was on an OpenAI-compatible server** (`--provider
   openai-compatible`): start that server the way it is started (LM Studio,
   llama.cpp's server, vLLM), or point `--base-url` at one that is running.

**"something is answering at ... and it is not the model server":** another
program holds the port, or a proxy in front of Ollama refused the request.
Check what is answering on that port, or point `--ollama-host` at the model
server. The next steps never suggest saving an API key here: Ollama's own API
reads none, so a key would not help.

**A large model that timed out can look like a connection failure.** A big
model on a cold start can take minutes to load. A request that reaches
`--timeout` is sent at most twice, and the error then says so (see "after N
attempts, M of them reaching the per-request timeout" below). Try a smaller
model first to confirm the pipeline works, then move up.

**If you run Ollama on another host,** pass `--ollama-host http://<host>:11434`.
Note that pointing at a non-local host means your code leaves this machine; the
scanner warns at startup, but the request is still sent.

## "Downloading N models this run calls", or "does not have a model this run calls"

**What happens:** before its first model call, every command that calls a
model asks the server about every model it will call. On a local Ollama, one
line names each model about to be downloaded, the flag that chose it and,
where the model registry records it, about how much; the download runs (its
progress is on the status line and in `status`), and only then is anything
sent. A scan that shows no setup screen or start-up card prints a `Models:`
line first, naming every model and the server.

**"the Ollama server at ... does not have N models this run calls: ...
--no-auto-pull is set, so nothing was downloaded and nothing was sent":** the
run was told not to download. Download each one with `ollama pull <model>` (the
next steps give each command), run without `--no-auto-pull`, or choose models
the server has (`concept-scanner models` lists them).

**"the Ollama server at ... answered that it does not have the model ...":** a
model went missing during the run, after the check before its first call
(someone removed it, or the server changed). Download it and run again.

**"downloading <model> (<flag>) to the Ollama server at ... failed, so nothing
was sent":** the server did not finish the download. Check the model's name
(`concept-scanner models` lists the ones this program recommends), then run
`ollama pull <model>` by hand, which prints the server's own words and says
whether the name, the network or the disk is the cause. On the setup screens
either failure shows the models screen again with the reason, so you can
choose another model.

**"remote model check failed before any inference":** an OpenAI-compatible
endpoint's model list does not hold a model the run named. Nothing can be
downloaded there: give a model id from that endpoint's own list, with the flag
the message names.

## The model is too large for this machine

**Symptom:** the scan is extremely slow, the machine swaps, or batches fail; or,
on a local Ollama, a line before the scan says a model "needs about N GB ... so
this run sizes it for N tokens", or the run stops saying it "still does not fit,
so nothing was sent".

**Cause:** before anything is sent, a run on Ollama's own API prices each model
on this machine: its weights, its context at the run's window across every slot
the server runs, and its prompt cache, against the machine's memory less a
reserve. A model that does not fit at the run's window is given the largest
window that does, with that line; below the smallest window a run can use, the
run stops instead. Each line names the model server whose loaded models it
read. When a model fits only if the server unloads another model, and that
model is not one this run loaded, a line says so before anything loads:
"loading <model> ... so that server will unload <other model> (N GB, kept
loaded indefinitely ...), which this run did not load". Only the server the
scan talks to is asked what it holds, so memory another model server on this
machine holds is not counted.

**Fix:** the models screen and the first-run picker flag profiles that exceed
your detected RAM; choose one they do not flag, or re-pick with
`concept-scanner init`. The smallest profile, **Fast**, needs about 17 GB, and
that figure is set by its grader (`gpt-oss:20b`): with `--skip-review` a Fast
scan calls only its discovery model, `qwen2.5-coder:7b`. A server running fewer slots
(`OLLAMA_NUM_PARALLEL`) needs less memory per model and keeps the full window. On
Apple Silicon, an `-mlx` build of the same model runs faster (choose Custom and
add the `-mlx` tag).

## "--<key> N is outside its range"

**Cause:** every adjustable value has a fixed range, and a value outside it is
refused before anything runs or is saved, naming the range.

**Fix:** give a value inside the range. The refusal's next steps name
`concept-scanner help <command> --json`, which lists every flag's range, and,
for a value `init` lists, `concept-scanner init --json`. A `0` on `--timeout`,
`--parallel-batches`, `--combination-max-components`, `--combination-max-candidates`,
`--locate-max-candidates` or `--locate-min-keywords` used to mean the built-in
value and is now outside the range: leave the flag out instead, and the run
takes the value saved with `init`, else the built-in one.

## "N values differ from their built-in ones on this run"

**Cause:** a flag, a value saved with `concept-scanner init --<key>`, or a
`CS_BUDGET_*` variable changed a value this run reads. The line names each one
and where it came from, and a scan records them in its `models.json` as
`settings_changed`, and in its `--json` answer's data under the same name. Every run also writes the list as `settings_changed` in its
`status.json` and in its first `--progress jsonl` event (`run_start`), `[]`
when nothing changed.

**Fix:** nothing, if you meant it. Otherwise drop the flag, run
`concept-scanner init --reset <key>`, or unset the variable.

## "the saved advanced settings name ..., which this version does not have"

**Cause:** the `"defaults"` section of `~/.concept-scanner/settings.json` holds
a key this version has no value for: one an earlier version had and this one
removed (`default-concurrency` and `default-remote-concurrency`, whose work
`--parallel-batches` does, and `native-request-timeout`, whose work
`default-ollama-timeout` does), or one a newer version saved into the same
file. It is ignored; the rest of the section applies.

**Fix:** `concept-scanner init --reset <key>` removes it. `init --reset all`
leaves it, because a key this version does not know may be a newer version's.

## A private GitHub repository: "git clone failed", or "a sign-in keeps its token in this machine's keychain, and there is none here"

A scan of `https://github.com/<owner>/<repo>` clones it with a GitHub token when one is
given, and without one otherwise. The token is `CONCEPT_SCANNER_GITHUB_TOKEN`, else
your GitHub App's in the keychain, else `GH_TOKEN` or `GITHUB_TOKEN`. Run
`concept-scanner accounts list` first: it says where the token would come from, never
the token.

- **No token, and the repository is private.** GitHub answers a clone of a private
  repository without a token as though the repository were not there, and the scan
  offers `accounts sign-in github` first. Sign in with your GitHub App (README,
  "Your own GitHub App"), or set `CONCEPT_SCANNER_GITHUB_TOKEN` (or `GH_TOKEN`) to a
  token whose account can read the repository. Your own git credential helpers are
  asked too, so a repository `git clone` reads for you is read by the scan.
- **A token was given and GitHub refused it.** The scan renews a token the keychain
  keeps once, then clones again with no token, where your git credential helpers
  answer; the message says both. If both fail: your GitHub App may not be installed
  on the account that owns the repository (Settings, Developer settings, GitHub Apps,
  your app, Install App), or not given that repository, or not given Contents
  read-only; or the token in `CONCEPT_SCANNER_GITHUB_TOKEN`, which comes before the
  keychain, is stale. `accounts sign-in` says which token a scan will read.
- **"the ... token kept in the keychain expired ... and cannot be renewed".** Its
  refresh token lasts six months; sign in again.
- **"no GitHub client is given".** `accounts sign-in` uses a GitHub App you register
  (README, "Your own GitHub App"); give its Client ID with
  `concept-scanner init --client-source github --client-id <client-id>`. It needs no
  client secret.
- **"device_flow_disabled" from GitHub.** Tick Enable Device Flow on your GitHub App's
  page and sign in again.
- **No keychain, or one that cannot keep a check value.** A container, the GitHub
  Action and a Linux machine with no desktop session have none, so `accounts sign-in`
  is refused before it sends you to GitHub, and says why; nothing is written to a file
  in its place. Give the token in `CONCEPT_SCANNER_GITHUB_TOKEN` instead.
- **"this machine's keychain did not answer ... within ...".** The keychain may be
  locked and waiting for its password. Unlock it, or give it longer with
  `--keychain-wait` (on the command, or saved with `init --keychain-wait <duration>`).
  A scan asks the keychain only after a sign-in kept a token there; `accounts
  sign-out github` removes both the token and that record.
- **"the sign-in to ... was not finished within ...".** `accounts sign-in` waits up
  to `--sign-in-wait` (fifteen minutes) for you to finish at the provider, then stops
  and closes what it listened on. Run it again.
- **An address the scan clones with your own git credentials instead.** Only the
  `https://github.com/<owner>/<repo>` form reads the token; `git@github.com:...`,
  `ssh://` and an address carrying a user are cloned as git would clone them, with your
  ssh keys or credential helper.

## A Google Drive folder, a Slack channel or a Discord channel: the fetch was refused

A scan of `gdrive://...`, `slack://...` or `discord://...` reads with your own token
and calls no model until the fetch is done, so a refusal here is the provider's or
the target's. `concept-scanner accounts list` says where each token would come from,
never the token; PROVIDERS.md, "Connected sources", says how to make one.

- **"no ... token is given".** None of these is read without one. Sign in to Google
  Drive (`accounts sign-in google_drive`), or give a Slack or Discord token on stdin
  to `accounts sign-in slack` or `discord`, or set its variable. A variable is read
  before the keychain.
- **"the scan target ... is not a ... target this program reads".** Each source
  takes one form: `gdrive://folder/<id>` or `gdrive://file/<id>`,
  `slack://<team-id>/<channel-id>`, `discord://<server-id>/<channel-id>`. A copied
  link (`https://drive.google.com/...`, `https://<workspace>.slack.com/...`,
  `https://discord.com/channels/...`) is not read as one: take the ids out of it.
- **Google Drive: HTTP 401, 403 or 404.** A 401 is a token Google no longer takes:
  sign in again (a client whose consent screen is in Testing gets refresh tokens
  that last seven days). A 404 is a folder or document this account cannot see, or
  an id that is not there. `gdrive://folder/<id>` naming a document, or
  `gdrive://file/<id>` naming a folder, is refused, saying which to give. One
  document Drive refuses for itself (a file it will not export, or one this
  account may see and not download) does not stop the scan: it is named as not
  read with Drive's reason. A refusal for the whole project (a quota, the API not
  enabled) stops it.
- **Slack: `invalid_auth`, `not_in_channel`, `channel_not_found` or `missing_scope`.**
  `invalid_auth` is a token Slack no longer takes. `not_in_channel` is a bot token
  for a channel the bot was not invited to (a user token reads every public
  channel). `missing_scope` names the scope the token lacks; the manifest in
  PROVIDERS.md gives all five. "the Slack token given is for the workspace ..." is a
  token of another workspace than the target names.
- **Discord: "... came back empty ..., at or above the share of 0.50".** The
  bot's Message Content Intent is off (Discord sends such a bot every message
  empty but one that mentions it): turn it on in the Developer Portal (the
  application's Bot page, Privileged Gateway Intents), then scan again. `code 50001`
  (Missing Access) is a bot that cannot see the channel: invite it to the server, or
  give it View Channels and Read Message History there. A forum is refused: give a
  post's own id, which is a thread.
- **"Note: N documents of the M given were not read: ..." or "Read N days of the
  ... channel's messages; not read: ...".** Not a refusal: the fetch names what it
  did not read, by why (an image or a shortcut; a document over
  `--drive-max-document-bytes`; documents past `--drive-max-documents`; one Drive
  refused; a Sheet's other tabs, where the Google Sheets API is not enabled; a
  channel's messages past `--channel-max-messages`, messages with no text, a
  thread Slack would not give, a person Slack would not name, or a Discord thread,
  which is a channel of its own; anything past `max-repo-size`). `source.json`
  beside the scan names every one.
- **"it asked this fetch to wait ..., longer than the 2m0s it waits at a time", or
  "it was still refusing after 6 requests".** The provider is rate-limiting this
  account or app, or failing; run the scan again later. Shorter waits are waited
  out as the provider says, up to five times a request.
- **"the request to ... failed".** No answer came back at all: check this
  machine's connection to the provider, then scan again.
- **"writing what the fetch read to this machine failed".** The disk is full or
  the data directory cannot be written; free space or fix its permissions.

## "repository too large" or "too many files"

**Cause:** a scan refuses a fetched source (a repository cloned from an
address, or a connected source) over its size or file-count limit (1 GiB and
10,000 files built in) once it is fetched and before any of it is read, and
removes what was fetched. A folder already on this machine is held to neither.

**Fix:** if the repository is yours to scan, raise the limit for one run with
`--max-repo-size N` (bytes) or `--max-file-count N`, as the refusal's next step
offers, or save it with `concept-scanner init --max-repo-size N`; or clone it
yourself and scan the folder. Neither limit can be set by a scanned
repository's `.env.local` or data directory.

## "another run (process N) is reading the folder this target is fetched into"

**Cause:** a scan of an address clears the folder it is fetched into and
writes it again, so a second scan fetched into the same folder while the first
runs is refused. Two addresses that end in the same name are fetched into the
same folder.

**Fix:** wait for the other scan to end (`concept-scanner status`), then run
this one again. If no scan is running as that process, remove the lock file
the message names.

## "the saved advanced settings ... cannot be read"

**Cause:** a value in the `"defaults"` section of
`~/.concept-scanner/settings.json` is the wrong kind or outside its range, so
none of the section is used and the built-in values apply to that run.
`concept-scanner init --json` names the problem in `advanced_settings_problem`.

**Fix:** `concept-scanner init --reset <key>` removes a value that cannot be
read, and `concept-scanner init --<key> N` replaces it with one that can; either
repairs the section, and the next steps beside the refusal give the reset for
each key. A section that is not an object at all is removed with
`concept-scanner init --reset all`, which also removes every saved output
budget. `init` will not save any OTHER value into the section while it cannot
read it, and says so with those same steps; correcting the file by hand also
works.

## Output looks truncated / "hit max_tokens" / "done_reason=length"

**Symptom:** a concept or a whole batch is cut off, or a log line mentions a
length/`max_tokens` limit.

**Cause:** the per-pass output budget was too small for that model's verbosity.

**Fix:** the scanner retries on truncation with a larger budget automatically,
and if a batch still does not fit it splits the batch and retries the halves. If
it still truncates, raise the budget for the affected pass:
`--budget-<name> N` on the run, `concept-scanner init --budget-<name> N` (or the
window's Settings) to keep it, or the `CS_BUDGET_*` variable (see
[PROVIDERS.md](providers.md)). The scan's discarded-generations note names the
stage and model each discard came from. Reasoning-heavy models spend more tokens
before the answer, so they need a larger budget.

If the log says the discarded text repeats itself (`looks_repetitive=true`),
the model was looping rather than writing a long answer: no budget fixes that,
and the scanner does not send that same request again. Changing the model is
what helps.

## "returned an empty completion" / the endpoint declined to answer

**Symptom:** a scan stops with an error saying a backend returned an empty
completion, usually naming a finish reason such as `content_filter`.

**Cause:** the endpoint accepted the request and generated no answer. The
message says which of three things the counts show:

- **"the model never ran"**: the server read no prompt and wrote nothing, which
  is what a model that failed to load returns. On a server on this machine this
  is most often a context window or slot count its memory cannot hold (a large
  window times eight slots, for instance); the message names the window the
  request asked for and, for Ollama, the server log that says why the model did
  not load. It is not a refusal, and the scan does not score it as the model's
  answer.
- **"a model on this machine does not decline"**: a local model read the prompt
  and wrote no answer, often because it spent its output budget reasoning (the
  message counts the reasoning when the server reports it).
- **"declined to answer"**: an endpoint on another machine read the prompt and
  generated nothing, most often a content filter declining that input.

**What it is NOT:** a malformed answer. Before this was reported properly the
same event surfaced as a JSON parse failure after a repair attempt, which sent
people looking at rate limits, keys and token budgets. The finish reason in the
message is the useful part: `content_filter` means the model declined.

**Fix:** there is no retry that helps, because the same prompt gets the same
answer, so the scanner fails immediately rather than paying for another call.
Options are to exclude the file or directory whose content triggered it with
`--exclude`, or to run the scan against a local model, where no content filter
applies. Source code that discusses a filtered subject can trigger a filter even
though the code itself is unremarkable.

## "after N attempts, M of them reaching the per-request timeout"

**Symptom:** a command fails with an error saying a request failed after two or
three attempts, some of them reaching the per-request timeout, and naming
`--timeout`.

**Cause:** a model call did not finish within `--timeout` (10 minutes built in).
A call that reaches it is sent at most twice in all (`timeout-attempts`), since
a call that took its whole timeout twice is not expected to finish a third time,
and no stage above the client sends it again (characterization's retries and
the multi-model synthesizer did, up to eight and six sends, until this
version); a call that failed in passing for another reason is sent up to three
times (`request-attempts`). The error counts the sends that timed out. A remote
request the endpoint rejects with a 4xx status other than 429 is not sent again
at all: the run fails with that status.

**Fix:** raise `--timeout` for a large model or a large batch, or choose a
smaller or faster model. On a local server, a model loading from a cold start
or another program's model holding the GPU makes calls slow; see "The scan is
slow". A strict Pass 2 stop for this reason can be resumed with a larger
`--timeout` (see "pass 2 validation degraded on batch N of M").

## The scan says "input truncation: NOT CHECKED"

**Cause:** the scan reached its model through `--provider openai-compatible`,
whose requests cannot carry a context window, so the server used its own, and
nothing could say what it is: the endpoint's listing gives no window for the
model, and on a server on this machine the measurement before the run could not
size it (the server reports no prompt counts, or counts that do not follow the
prompt). A prompt cut to a fixed size is still found, from the server's own
counts, and stops the run; a prompt cut once, just past the window, may not be.

**Fix:** for a local Ollama, give `--provider ollama`, or its `/v1` URL, which
is run on Ollama's own API. For LM Studio, llama.cpp or vLLM, load the model with
a context of at least 32k tokens. On a remote provider whose listing gives no
window, this line is expected.

## The run waits for minutes before it starts, after "Measured the window ..." or before it

**Symptom:** with `--provider openai-compatible` and a server on this machine,
nothing happens for a while before the first stage.

**Cause:** the server does not say its context window in an API this tool
reads, so the run measures it: three prompts for each model, the last one the
size of the window, and a fourth where the server cut that one, to confirm the
window the cut implies. A large model takes minutes to read that (about seven on a
31B model on an M2 Max). The run waits once for each prompt, up to ten minutes
(`describe-measure-timeout`), and does not send it again.

**Fix:** nothing is wrong. To skip the wait, say the window once, and later runs
on that endpoint use it: `concept-scanner models describe <model> --provider
openai-compatible --base-url <url> --window <tokens>`. llama.cpp's server, LM
Studio (for a model already loaded) and vLLM say their window themselves and
are not measured. On a slower machine, raise `describe-measure-timeout`. A
server that cuts a prompt to about its whole window cannot be measured this
way, since its cut looks like a halving of a window twice the size: the fourth
prompt is cut too, the window is reported as not measured, and the run asks for
it, which the same `models describe --window` answers.

## "nothing says what <model> is": the run stopped before sending anything

**Symptom:** a command run with `--provider openai-compatible` stops with exit
code 1, saying nothing says what a model is at an endpoint.

**Cause:** the run needs the model's context window before it sizes anything,
and, on an endpoint off this machine, the most it writes in one answer. Nothing
gave them: the endpoint's model list does not (OpenAI's own list, for example,
gives no windows), the model is not one this tool recommends, a server on this
machine could not be measured, and you have not described it. At a terminal the
run asks instead, once, and saves the answers.

**Fix:** run the step the error gives, once for that endpoint: `concept-scanner
models describe <model> --provider openai-compatible --base-url <url> --window
<tokens>`, with `--max-output` too for an endpoint off this machine. On a server
on this machine the window is the context length you loaded the model with; the
line printed before the error says why the measurement could not size it. If it
says the server did not answer a long prompt, the server is usually short of
memory or running on the CPU: load the model with a smaller context, or fewer
parallel slots, and the measurement then works (`--measure` in place of
`--window` runs it again).

## "refuses a prompt of the 32768 tokens this tool sizes for", or "cuts" one: the run stopped

**Symptom:** a command run with `--provider openai-compatible` against a server
on this machine stops with exit code 1 before sending anything, saying the
server refuses, or cuts, a prompt of the size this tool sizes for.

**Cause:** the server loaded the model with a context window smaller than
32,768 tokens. Unlike Ollama, it refuses a prompt longer than its window, or
shortens it to a length that does not show the window. Either way the window is
smaller, by an amount this shows nothing about, and this server does not say
its window in an API this tool reads (llama.cpp's server, LM Studio and vLLM
do, and are read) or in the refusal itself (llama.cpp's and vLLM's do, and a
run is then sized for the window named).

**Fix:** say the window once, and the run is sized for it:
`concept-scanner models describe <model> --provider openai-compatible --base-url
<url> --window <tokens>`. Or load the model with a context of at least 32,768
tokens.

## A concept says it was not characterized: its file did not fit

**Symptom:** a scan finishes, and a concept ships marked not characterized, with a
held-back row (`held`, `review --why`) naming an estimate and a window, and
`components.json` says `not_asked`; the run warns how many.

**Cause:** characterization sends the file a concept cites. When the whole file
does not fit the model's window, it sends the part of the file discovery read
the concept from instead (`provenance.part` on the concept says which, and
`characterized_from` whether the whole file or the part was sent). When even
that part does not fit, nothing is sent, so the run is not lost to a cut prompt.
The plan and a dry run count such files before the scan runs.

**Fix:** a model, or a server setting, with a larger context window; a smaller
`--budget-characterization` also leaves more of the window for the file, at the
cost of a shorter answer. Separately, any prompt is refused before it is sent
when its estimate passes the window by more than `input-presend-tolerance`
(1.67 times, because the estimate runs high); `init` changes it.

## "the server cut the prompt of a call": the run stopped

**Symptom:** a scan, `combine`, `locate`, `patterns` or `figure draw` stops
with exit code 1 and an error saying the server cut the prompt of a call.

**Cause:** the model server applied a smaller context window than the one this
tool sized its prompts for, and dropped part of a prompt before the model read
it. The server's own prompt count shows it: the half-window count Ollama and
llama.cpp keep when a prompt is too long, or exactly the same count for two
prompts of clearly different sizes. Usually the server loaded the model with a
small context (a default of 4k is common), or another program reloaded it
smaller while the run was going.

**What is kept:** a scan writes no scan. The error names `unfinished.json` in
the run's own folder (`runs/<run-id>/` under the data directory), with `stage`
`input-check` and every concept the scan had in `pending`; any of them may come
from the prompt that was cut. The other commands save nothing.

**Fix:** for a local Ollama, use `--provider ollama`, which sets the window on
every call. For LM Studio, llama.cpp or vLLM, load the model with a context of
at least 32k tokens. Then run the command again.

Since characterization no longer sends a prompt it knows is too large (the
entry above), and any prompt estimated well past the window is refused before
it is sent, this stop is rarer: it means a prompt estimated to fit did not, or
the window changed under the run.

## The scan finished but shipped 0 concepts

Several distinct causes, in order of likelihood:

1. **Everything found was scored below the minimum distinctiveness score and held back.**
   The summary says how many were also classified `textbook`. `held <scan-id>` lists
   them, `review <scan-id> --why <ref>` shows one in full, and
   `held <scan-id> --set <ref>=wrong` releases one into review with no second scan.
   A new scan with `--include-textbook` keeps them all, or change `characterized-min-score`.
   A mechanism the model places at `textbook` or `adapted` on technical
   distinctiveness scores 0.2 or 0.4, below the minimum of 0.50;
   `--characterized-min-score 0.3` holds back only `textbook`.
2. **A verbose frontier model was the multi-model primary on a thin repo.** Very
   capable models can produce an empty set on small inputs. Use a lighter
   primary model (see "Choosing a model" in the [README](../README.md)), or scan a
   larger, more substantive repository.
3. **The repository's core was excluded.** See "Results look thin or wrong"
   below.
4. **`--docs-only` was passed and the repository has no MARKDOWN.** That mode
   reads documentation and nothing else, and only `.md` counts: `.txt`, `.rst`,
   `.adoc` and `.org` are excluded by design so that prose fixtures holding
   third-party text cannot enter as source. So a repository documented in
   reStructuredText or plain text selects nothing. The scan says which case you
   hit rather than leaving you to infer it: it warns that `--docs-only` selected
   no files, and names the documentation-shaped extensions it skipped if there
   were any. It does not fall back to the code on purpose, because a silent
   fall back would hand you a code scan when you asked for prose.

## Remote scan: "a pass degraded, consider re-running"

**Symptom:** a remote (cloud) scan completes but a next-step note says a pass
degraded.

**What it means:** the classification pass (Pass 2) did not complete on some
batches. The scanner keeps the discovered concepts rather than dropping them,
but they are **not classified** on that run, so the ranking and the `textbook`
hold-back are less reliable.

**Fix:** the default cloud grader model was validated to complete Pass 2
reliably. If you are seeing this error:
1. **If you passed `--secondary-model` explicitly**, try omitting it to use the
   validated default (on OpenRouter; any other endpoint needs one named).
2. **If using the default**, re-run (transient network issues can cause this),
   or try a different `--secondary-model`.

## "pass 2 validation degraded on batch N of M": the scan stopped

**Since 2026-10-28 this is not what an ordinary scan does.** A batch the
classifying model cannot classify no longer stops your scan: the run carries on
and tells you what it fell back on, naming each concept it had to take the
discovering model's own score for and counting them in the run's summary, its
caveat and `--json`'s notice. So read this section only if your run asked for
the strict behaviour, which a measurement does on purpose; otherwise look for
the sentence about a classification that is not independent.

**Symptom:** a scan stops with exit code 3 and an error saying Pass 2
validation degraded on a batch and strict validation is on.

**Cause:** the classifying model could not classify one batch: its answer
could not be used, the call failed, or the answer was cut off. Strict validation
stops the scan rather than ship concepts graded only by the model that found
them. Before stopping, Pass 2 sends a failed call again only when a second send
can succeed: an error in passing is sent again, an answer that could not be used
is asked for once more (`pass2-max-attempts`, 2), and a call that reached
`--timeout` is sent at most twice in all (`timeout-attempts`, 2). A cut answer,
a refusal and any other failure that would repeat are not sent again.

**What is kept:** the error names `unfinished.json` in the run's own folder
(`runs/<run-id>/` under the data directory). It holds every concept classified
before the failure (`done`), and the rest, unclassified (`pending`), with the
batch that failed (`step` of `steps`), and what a resume needs: discovery as it
ran, every batch Pass 2 finished, a hash of every collected file, the models
with the weights each name pointed at, and the scan's settings. It is not a
scan: `review` and `export` do not see it.

**Fix:** resume it. The error's first next step is the exact command,
`concept-scanner scan <path> --resume <run-id>` with the flags that make the
run's choices (for a scan started on the setup screens, the flags that make
the screens' choices, with the plan they chose saved under the scan's id in
your home folder), and `concept-scanner status <run-id>` offers it too, as does
the window's Running screen for the newest run: it re-uses discovery and every
batch Pass 2 finished, sends the rest, and saves a new scan. It is refused,
with the reason, when a file, a model or its weights, a setting the run used
or this program's version changed since; a choice given another way that
decides the same thing compares equal, and the timeout, the retries, how the
run is shown and the spend ceilings may change, so a batch that timed out can
be resumed with a larger `--timeout`. On a hosted provider the scanner knows
by its address, `--parallel-batches` may change too, so a scan a provider's
rate limits stopped can be resumed with fewer requests in flight. A record written by an earlier version of
the record (`unfinished.json` before 3.3.0) is refused; run that scan again.
When `status` offers no resume it says why (`resume_refused`), for example: the
record is another version's, its parts disagree, it names another repository or run, or
it sits in a data directory inside a git work tree and this machine did not
write it. A local classifying
model can answer the same request differently after its server restarts, so the
batch that failed may pass. If the log says the answer was cut off repeating
itself, a different `--secondary-model` avoids it, and that is a new scan
rather than a resume.

## Results look thin, or describe the wrong part of the repo

**Symptom:** the concepts describe peripheral code (an SDK, docs, examples) and
miss the core, or there are far fewer than expected.

**Cause:** the repository's core is in a language or file type the scanner does
not scan, so only the peripheral files were read; or the repo is small.

**Fix:** the scanner prints an **exclusion summary** at the end of a scan listing
what it skipped and why. Read it. If the core was excluded, that is expected for
unsupported languages. Use `--exclude` to drop noisy directories (vendored code,
generated files, fixtures) so the signal is not diluted. Folders named `build`,
`dist` or `coverage` are skipped as generated output when git ignores them or
tracks nothing in them (by name alone where git cannot answer, outside a git
checkout or without git), and caches such as `.next` or `__pycache__` by name;
the scan prints which folders it skipped, which rule skipped each and how many
files each held, and names any of those folders it read because git tracks
them. Pass `--keep-dir <name or path>` (repeatable) to read one. A `data` folder
is read; this tool's own data folder never is. A dependency folder (`vendor`,
`node_modules`, `Pods` and the like, or a Python environment holding
`pyvenv.cfg`) is never read; where its project's ecosystem says where it keeps
its dependencies, that decides, so a Go module's own `vendor` beside `go.mod`
is skipped while a package named `vendor` deeper in the module is read, and the
summary names the rule that decided each folder. A file with no known
extension whose first line names its interpreter (`#!`) is left out and
counted as a script; pass `--include-scripts` to read such files, less those
that are binary, minified or marked as generated. Folders that are
checkouts of their own (a git worktree, a submodule, a repository cloned inside
yours) are skipped and counted as "in other checkouts", because their files
belong to another commit or another repository; scan such a folder directly to
read it. Very small repositories produce non-representative results; try a
larger one to gauge the tool.

If the summary says files were left "outside this scan's coverage", the scan
read part of the repository on purpose (see the next section), and `arc.json`
beside the scan lists which files.

## Reading part of a repository: setup screens, `--coverage` and `--after`

**"Note: no setup screens (...), so this scan reads every file."** The screens
run only with a person at a terminal and a live display. A coding agent, CI,
`--json`, `--no-interactive`, `--progress plain`, a redirected stream or a
background job turns them off, and the note names which. The scan then reads
every file, as before; to read part of the repository first without the
screens, pass `--intent "..."` or `--intent-from-docs` with `--dry-run`, which
suggests how much to read first from the repository's size and your model
profile, and whose next step plans that read.

**"--coverage N reads part of the repository, outward from its purpose, and
needs one."** A coverage below 100 needs a purpose to rank by: pass `--intent`,
`--intent-file` or `--intent-from-docs`, or `--after` to read more after an earlier scan.

**"... this run has none: no document describing the project was found"** (or
"... kept no path for any behaviour", or "the folder tree does not fit the
model's window"). With nobody at the terminal, a partial coverage with no
centre is refused rather than turned into a read of every file, so a run asked to read
30% never reads, and pays for, the whole repository. Type the purpose with
`--intent`, or run with `--coverage 100`.

**"N dropped: ..." on the intent screen, or "dropped ...:" under the plan's
Intent line.** A behaviour the model stated is kept only when it has text,
cites a document the call was sent, and quotes that document with at least ten
letters over two words; past the eight an intent keeps, the rest are dropped.
Each dropped one is named with its cause there, in a `--dry-run`'s notice, and
in `intent.json` and a saved plan's `intent` (as a code: `no_text`,
`file_not_sent`, `quote_too_short`, `quote_not_in_file`, `over_limit`). If most
are dropped, the documents may not describe the code, or the model may be
paraphrasing; type the behaviours you care about on the intent screen.

**"Locate dropped N paths: ..."** The model named a path that is not among the
files this scan can read, one that leaves the repository, one it had already
named for the same behaviour, a behaviour number the intent does not have, or
more paths than are kept; the line says how many for each. Nothing is ever
opened because a model named it; each pick is recorded with its cause in
`intent.json` and ignored.

**"folders only, N deep" in `intent.json`.** The repository's file list was too
long for the model's window, so the call that names the paths implementing
each behaviour was sent its folders down to that depth instead, and the model picked folders. Each folder pick's weight is
spread over its files.

**"a starting estimate from another machine's recorded scans, set high on
purpose".** This machine has not recorded that stage's calls with that model
yet, so the stage is priced from starting rates taken from scans recorded on
another machine, each at the slow end of what was recorded, and the estimate
errs long. Each stage's own calls replace its starting rate once this machine
has made them. A starting rate is a value `init` saves (`init --json` lists the
`starting-...` keys) if yours runs faster or slower.

**"rough: ..." beside a time.** The stage's price rests on fewer than 20 of this
machine's calls (`chars-per-token-min-calls`), so it can move as more are
recorded.

**"plus N stages not priced" or "not priced, so left out: ..." in a time.** A
stage the scan runs could not be priced, and the figure leaves it out. The figure
is not a lower bound, because each priced stage is itself an estimate with a
range, so it is never called "at least". A stage goes unpriced when its calls
are counted only once an earlier stage has answered (Pass 4, tests as evidence,
the semantic batches, Pass 5 until it has the shipped concepts), or when it has
neither recorded calls on this machine nor a starting rate (Pass 5, whose dry
run shows the count it cannot yet price). The estimate's basis names each one.

**"at least ... left in all" or "rest unknown" on a running scan's line.** While a
stage still to come cannot be priced, the running scan's line gives only a lower
bound: each stage's remaining calls, each at the quickest call of that stage an
earlier scan on this machine made, once earlier scans have made 8 of them
(`estimator-min-calls`). A stage priced from the starting rates, one guessed from
other models' calls, or one earlier scans made fewer calls of, adds nothing to
it, and neither do this scan's own
calls, since a stage can send its largest calls first. So a first scan on a
machine usually reads "rest unknown" there while the stage's own ETA still shows,
and a later scan reads a figure the rest of the scan does not go below.

**"extrapolated past the largest call on record".** The stage's calls will send
more than any call of that stage this machine has recorded, so its price
carries what was recorded to a size nothing has measured, and can be further
off than the range says.

**"no read fits in --time-budget ...".** Even the smallest share the budget
could choose is estimated, at the high end of its range, past the budget. The
message names that share and its estimate; give a larger `--time-budget`, or
read that share anyway with the `--coverage` it names. On a first run the
estimate is a starting estimate, set high on purpose.

**"No profile has a time for ...".** `models --workspace` was given an address,
which a scan clones before it reads anything, or a folder that is not there, or
the scan's flags have no time estimate (`--two-phase`); the profiles are listed
without a time. Under `--two-phase` the multi-model profile can still have a
time that leaves a stage out, and the line names the profiles that have none.

**"--after ... scanned another repository" or "no arc.json beside that
scan".** A read of more files continues the same repository's scan history, and
reads the
earlier scan's `arc.json` from the same data directory. Run it against the
repository the earlier scan read, with the same `DATA_DIR`.

**"--after ... collected its files with --exclude ... and this run with the
defaults".** A read of more files collects the same set of files as the scans
before it,
so it needs the same `--exclude`, documents and tests modes,
`--include-clients`, `--include-fixtures` and `--include-scripts`. Give it the flags the message
names; the command to read more that a scan prints at its end already carries
them.

**"--after ...: its arc.json is version ..., written before a covered file had
to have reached the model".** That record came from an earlier build, whose
list of covered files could include files the model never read. Start a new
first scan.

**"Note: --after ...: its coverage record is inside the repository being
scanned ... not trusted to say which files were read; so this scan reads every
file, as a first scan, and continues no scan history."** The data directory is inside
the repository you are scanning, or inside another git checkout (`DATA_DIR`
names a folder there, or you are in the container image or the Action, which
keep scans in the repository's `data`), so a repository could have put a scan
record there. A read of more files trusts such a record only if this machine
wrote it:
each scan keeps the digests of its records in your home folder
(`~/.concept-scanner/repos/`), and the record must still match them. If the
note says it "has changed since", the record was edited after it was written.
Nothing in an untrusted record is believed (not its files, drops, renames or
ancestors), so the scan reads every file and starts a scan history of its own; it
says so in that note, in its `--json` notice, in its `coverage`, and in its
status line, which names no earlier scan. Until this version such a scan was
refused. To read more after the earlier scan instead, set `DATA_DIR` outside the
repository, where nothing
in it can write. In the container image the working directory is the mounted
repository and the home folder belongs to the container, so mount a data
directory from outside the repository and keep it between runs if you want to
read more there.

**"... its arc.json is in a data directory inside a git work tree ... not
trusted to say which scan history the scan belongs to"** (in `review` or the scan
list). The same rule, applied where no repository is named: a coverage record
in a data directory inside any git checkout places its scan in a scan history only
if this machine wrote it. The scan is still listed and can be reviewed on its
own.

**"N covered file(s) changed since an earlier scan read them".** A read of more
files never rereads a file its scan history covered, even when the file has
changed since;
it lists them in `arc.json` (`changed_since_covered`). To read them again, start
a new first scan rather than reading more.

**"--after ...: its scan history has already read N% of the scannable bytes ..."**
(or "has already read every scannable file"). A read takes the file that
crosses its share, so a 30% scan can read 50%, and reading more up to 30% then
has nothing to read. Pass a higher `--coverage`, or 100 to read the rest;
leaving `--coverage` out reads the suggested read of more files: as many more
files of the repository's average size as the scan's model profile reads at a
time, past what the scan history has read.

**"This branch has covered N% of the scannable bytes so far (...); every branch
of this scan history together M%".** Two reads of more files after one scan are
two branches, and the second reads again what the first read, so the shares
the passes record add up to more than the repository holds. `arc.json` says
which part is which: `reread_share` is what a pass read that an earlier pass
had read (a second branch's overlap, or a `--changed` pass's re-reads), and
`repository_share` what every branch has read together. Each pass's
`achieved_share` less its `reread_share`, summed, is the last pass's
`repository_share`, as long as the repository's scannable files have not
changed between passes (each pass divides by its own). A pass on another branch
whose record could not be read, or is not trusted, is left out and named in
`peers_not_read`, and the line says "at least" the share. To read more without
reading a branch's files again, continue that branch: `--after` the newest pass
of it, which the plan names when a read would start a second branch.

**`not_reached` in `arc.json`.** These files were among those the scan set out to read and never
reached the model (past a batch's budget, or grown past the read cap after the
plan was made; with `--multi-model`, their extraction failed or did not fit the
synthesis prompt). They do not count as covered, so the next read of more files
reads them. A file already over the read cap when the plan was made is in no
read at all: the plan names it (the next entry).

**"N file(s) over the ... read cap: ... is not read; a scan given
--max-file-size-bytes N reads it".** A file larger than the read cap (102,400
bytes built in) is collected and not read, by any read at that cap. The plan,
a `--dry-run` (its notice, and `oversize` in the saved plan) and the finished
scan's **Coverage** line name each one, largest first, with its size; the value
given is the largest file's size, so a scan given it reads them all. A file
larger than one discovery call is then read in parts, which costs a call per
part, and characterized from the part a concept came from when the whole file
does not fit. A `--multi-model` scan reads no file in parts: it sends each file
whole to each model, so a file too long for each model's window is not read,
and the scan counts it as too long for the window, not over the read cap; a
model with a larger window reads it. `init --max-file-size-bytes N` keeps the
value for later scans.
The largest read cap there is is 6,553,600 bytes; the line says so when a file
is larger than that.

**"Warning: pin X pinned no file: ..."** A pin (`--pin`, or a pin a saved plan
carries) named none of the files the scan can read, and the scan ran without
it. The rest of the line says why and, where something changes it, what does:

- **over the read cap**: the file is larger than the read cap; the line gives
  the `--max-file-size-bytes` value that reads it (the entry above).
- **this scan history drops**: a `--drop`, a saved plan's drop or one an earlier
  pass of the scan history made takes it out, and a read of more files keeps
  its scan history's drops. A new first scan without that drop reads it.
- **collection left out**: the file is a test file (`--tests source` reads it),
  documentation the documents mode left out (`--include-docs` reads it),
  outside every `--only` path, matched by an `--exclude` glob, or of a kind no
  scan reads.
- **under a folder a scan skips**: a folder on the way to it is vendored code,
  generated output, a client or examples folder, a test harness, fixtures, or a
  checkout of its own; the line names the folder and the flag that reads it,
  where one does.
- **no file or folder of the repository has that path** (or, for a glob, none
  matches it): check its spelling. A path is read relative to the
  repository's root, without its letter case.

The saved plan and `arc.json` record every pin's outcome under `pin_outcomes`.

**"N document(s) not sent: over the budget or the model's window."** The intent
call is sent about 24 KB of documents at most, and no more than the model's
window holds. A document past either was not read for the purpose, and
`intent.json` lists it under `documents_not_sent`; untick a larger one to make
room.

**"Semantic batches, which no estimate prices, made N more calls, sent ..., and took ...".** The
estimate counts the size-based discovery batches. Semantic batching decides its
batches with a model call during the scan, so it cannot be priced in advance;
its calls are reported apart and recorded in `arc.json`.

## The scan is slow

**Symptom:** a scan takes a long time, mostly after discovery.

**Cause:** characterization (scoring each candidate) is most of the wall-clock
time, and it is bounded by your GPU, not by parallelism. A repository can yield
hundreds of candidates.

**Fix:** this is expected; a large repo is a long scan. Use a smaller/faster
model or `--exclude` to cut the candidate count. Concurrency flags will not help
if the GPU is already saturated.

**If the slow part is the step "Reading which declarations depend on which"**,
before any model is called: every scan reads its code's dependency graph once,
and on Go code that runs the go command, which can download the modules the
code imports when they are not already on this machine. A first scan of a large
Go repository, or one on a machine with an empty module cache, is slower here;
later scans reuse the cache. `combine` on a stored scan reads this graph again
for each scan of the history, at the commit that scan read, so it pays the same
step once per scan.

**If the scan says "model reload" while it runs, or ends with a "model
reloads" or "spill" line**, on a local Ollama, the slowness had a cause outside
the scan, and `models.json` beside the scan records it:

- **"model reload: <model> was loaded again for one of this run's calls"**,
  printed as it happens: the call's server reported loading the model, and the
  run had already had it loaded, so something unloaded it in between. A
  stage whose time left is priced from its own steps is then priced again
  from the steps that begin after it (`eta_basis` reads `stage-since-reload`
  in the status file), since the load made the steps before it misleading,
  the one that paid the load among them; a stage priced from recorded calls
  counts this one among them without its load time, as no recorded call's
  price includes one, and the note says which. The closing line below counts
  the same calls by the same rule. A scan that reuses discovery answers
  unloads its model itself once, to check one of them against a server that
  does not hold it; the load that follows is the scan's own, written to the
  run log and counted apart in `models.json` (`loads_after_own_unload`), and
  never said as a reload.
- **"model reloads: <model> was loaded N times during this scan"**, or **"was
  loaded for N of this scan's calls"**: something unloaded the model between
  calls, usually another program's model needing the memory, or the server's
  idle timeout; when the line names other windows, another program loaded the
  same model at a window of its own. The first form reads the server's own log;
  the second counts the scan's own calls that had to wait for a load, and is
  what you see on a server whose log this tool cannot read (one you started
  yourself, or one on another machine), where it cannot say at which windows.
  Every load costs the load time and the server's cached prompt. Stop the other
  program's model during a scan, or give the server more time before it unloads
  an idle model (`OLLAMA_KEEP_ALIVE`).
- **"spill: <model> ran partly on the CPU when this scan ended"**: part of the
  model was held off the GPU, which makes every call much slower. The run sized
  each model to fit before it started, so something else took memory meanwhile.
  Run fewer slots on the server (`OLLAMA_NUM_PARALLEL`) or close other programs
  that use the GPU.
- **"left loaded: <model> holds N GB on the model server at <address>"**: the
  scan loaded the model and the server will keep it loaded long after the scan
  (more than `model-left-loaded-after`, 10 minutes, past its end), because the
  server's keep-alive is longer than its default (`OLLAMA_KEEP_ALIVE`). The line
  says until when, or that the server was asked to keep it until told, and
  `ollama stop <model>` unloads it now. The program does not unload a model
  itself.
- **"prompt reuse: <stage>'s N calls reused X% of the M prompt tokens they
  read"**: that stage's calls open with the same text (documentation matching's
  calls each open with one part of the documentation list), so a server that
  keeps its prompt cache reads that text once, and this one read it again on
  nearly every call. The line names three usual causes: another program's
  requests between the scan's, a server started with its prompt cache off, or
  several slots each reading the text once. Run the scan alone on the server,
  with one slot, if the stage was slow.

## Two scans of the same code give different results

**Symptom:** scanning the same commit twice with the same model produces a
different set of concepts.

**Cause:** usually the model server, not the scanner. A server with more than
one slot per model (Ollama's `OLLAMA_NUM_PARALLEL` above 1) runs concurrent
requests together, and that changes each one's output; the scanner sends up to
`--parallel-batches` requests at once (by default one at a time to a server on
this machine, 10 to OpenRouter and 4 to another remote endpoint, unless you
gave or saved another number). A server that was restarted
or upgraded between the scans can also have loaded the model with different
settings, and a model tag can point at different weights after a pull.

**Fix:** run one request at a time when you need the same output twice:
the default on a server on this machine, unless a number is saved
(`concept-scanner init --json` shows `default-parallel-batches`, and
`concept-scanner init --reset default-parallel-batches` removes it; `init`'s
picker opens on this rule and saves a number only when you change it), or
`--parallel-batches 1`.
Such a scan also reuses the discovery answers of earlier identical requests
(the `Discovery cache:` line says how many); `--verify-cache` asks every one
again and reports any that no longer reproduce, which is how to tell a stale
answer from a server that changed. If `--verify-cache` exits 1 saying it
checked nothing, the cache was off for that scan (the `Discovery cache:` line
says why: batches at once, two-phase, `--multi-model`, `--record-examples`, or
`CS_DISCOVERY_CACHE_OFF`); run it with `--parallel-batches 1` and none of
those.
Two scans that found the same concepts list them in the same order (since
2026-10-08; before that the order changed from run to run, so compare by id).
A concept's classification label can still differ between two scans run one
batch at a time: the default classifying model, `gpt-oss:20b`, was measured
answering identical requests differently on 2 of 17 concepts. The cause is the
model server's own prompt cache, which keeps what earlier requests left and
restores it for later ones, so an answer can depend on what the server answered
before. On Ollama 0.35.1 it is off when the server is started with
`LLAMA_ARG_CACHE_RAM=0` in its environment; with that set, 82 identical
classification requests got the same answer to the byte across four runs with
different histories, and no slower (measured 2026-10-10, that one model). It is
the server's setting, not this tool's.
To see what each scan ran on, compare the `models.json` files beside the two
scans: each records the model's weights (`digest`, and `blob` under `server`),
the server's version, and the runner each model loaded with (`slots`,
`flash_attention`, `batch`). Two scans that differ in any of those are not
expected to match.

With `--multi-model`, a file whose content, model, extraction prompt and
request settings match an earlier scan's is read from the extraction cache
instead of being sent again, so a second scan reuses the first one's
extractions. The model is the model as served (the weights its name points
at, the server's version and host), the request settings include the think
setting, pinned penalties, an endpoint's extra fields and the schema sent, and
the name the prompt gives the file is part of the match; a backend that cannot
say what serves it is not cached, and the run says so. A cached answer is read again with the current version's rules
each time, and folders an older prompt wrote are removed the next time a
multi-model scan opens the cache, so the first multi-model scan after an upgrade
that changed the extraction prompt extracts every file again. The cache is in
your user
cache folder: `~/Library/Caches/concept-scanner/extractions` on macOS,
`~/.cache/concept-scanner/extractions` on Linux (or under `$XDG_CACHE_HOME`),
and `%LocalAppData%\concept-scanner\extractions` on Windows. Move it aside for
a scan that extracts every file afresh. Versions before this one kept it in a
`cache` folder where the scan ran; that folder is no longer read and can be
deleted.

## "Changed while scanning": the repository changed during a scan

**Symptom:** the scan's summary has a `Changed while scanning` line, and its
last line says the tree it read changed while it ran.

**Cause:** a scan records the commit once, when it starts, and reads each file
when the discovery call holding it is sent. A file edited after the scan read
it, or a checkout moved to another commit while the scan ran, leaves concepts
that describe the files as they were read, which neither the recorded commit
nor the tree at the end holds. `summary.json`'s `tree_changed` lists the commit
at the start and at the end, the files the scan read that changed after it read
them (`changed_files_read`), and the cited files that already differed from the
commit when the scan started (`cited_files_differing_at_start`), for which a
link at that commit may not show what was read. A scan that read part of the
repository compares each file it read by its content; any other scan compares
with git, which cannot see a file that already differed from the commit when
the scan started and was edited again (`residual` says so).

**Fix:** scan again once the repository is settled. For a scan that read part
of the repository, `scan --after <scan-id> --changed` reads the changed files
again, and the line offers it. Committing before a scan keeps a link at the
scan's commit pointing at what was read.

## Why was this concept held back?

**Symptom:** a concept you expected is missing, or `held <scan-id>` lists it.

**Fix:** `review <scan-id> --why <concept-id-or-name>` says which gate held it,
what the gate measured, who the verdict points at, and, when a number decided
it, the setting by the key you would give `init`, with its built-in value, any
value you saved, and how to change it. `scan --verbose` prints the same for every
concept held back at the end of the run. These verdicts are about what a
concept says rather than how it scores:

- **`required_field_missing`**: characterization answered, and after the
  scanner asked the model once more for the missing fields, the concept still
  lacked one its record requires (its category, technical approach, key
  insight, inputs and outputs, or components and how they interact). It is held
  back rather than shipped incomplete.
- **`required_field_repair_failed`**: a required field was empty and the call
  that asks the model for it again failed, so it could not be filled. The
  detail names the error, and scanning again may fill it.
- **`copied_test_data`**: with `--tests source`, the concept's name or summary
  copies data a test file constructs, or the placeholder that masked it, so it
  may describe a fixture rather than your code.
- **`copied_test_data_field`**: the concept shipped, but one field of its
  description repeated a test's data word for word and was left out; the row's
  detail names the field.
- **`axes_unanswered`**: the concept shipped without its engineering axes after
  being asked for them twice.

**If you think a gate was wrong:** `held <scan-id>` lists what every pass of
the scan history held back, each row with a ref, and `held <scan-id> --set
<ref>=wrong --note "why"` records that the concept should have shipped
(`=right` that the hold was right). That judgment is what tells a gate that is
right from one that is broken; until somebody makes it, `held` reports only how
many holds are waiting. Each concept row shows the lines of the file it cites
and their excerpt, where it has them, so a hold can be judged from the code, and
`held --json` also gives the concept's scores and, on a rescue or corroboration
row, the witnesses that decided it. The window's Held back tab, beside a scan's review,
does the same. A row recorded for a concept that shipped (`axes_unanswered`,
`copied_test_data_field`, `characterization_incomplete`, and
`corroboration_not_judged`, a concept the corroboration gate could not judge
for want of its distinctiveness axes) is listed apart and takes no judgment.

## A combination is missing, or `combine` asked about fewer candidates than the cap

**Symptom:** a combination you expected is not among a scan's, or `combine`
at a larger `--combination-max-candidates` asked about fewer candidates than
the cap, or said every candidate it found was a member set an earlier run
asked about.

**Cause:** Pass 3 asks the model about the top candidates by graph score, with
a share kept for combinations of three or more concepts and a penalty for
concepts already chosen, so a run at a larger cap is not a superset of a
smaller one. A combination is its exact set of concepts: two that differ by
one concept, such as `{A,B,C,D}` and `{A,B,C,E}`, are two combinations, and
both are kept. A re-run of `combine` asks only about member sets no earlier
run asked about, over the scan, any pass of its scan history it reads, or a
scan it continues: the stored combinations, and the candidates the held-back
records hold. The count of skipped candidates `combine` says is of those
member sets, each asked before; a skipped candidate uses none of the cap. A
candidate whose call failed, whose answer was incomplete, or whose answer
below the minimum synergy its row did not keep is asked again, ahead of any
new candidate, so it takes `--combination-max-candidates` first (the highest
graph score first; any the cap leaves are asked first next time), and what that
run decides replaces its row; a row you judged with `held --set` stays as you
judged it, and its candidate is not asked again. A candidate whose set is
already a stored combination, such as a pair another candidate's answer
narrowed to, is not asked again either: a run retires its row. A row held below the minimum
keeps the model's whole answer and the model that gave it, which `held` shows,
and a digest of what decided it: a run at a lower `--combination-synergy-floor`
ships that answer from what was saved, with no call, when the question it would
ask is unchanged, and asks about the candidate again, saying which input
changed, when it is not (a changed model or setting, system prompt or concept,
or an answer saved under `--two-phase`, which keeps no digest).

**Fix:** `held <scan-id>` lists what each candidate that did not ship came to,
with its graph score and rank: `combination_declined` (the model answered that
the concepts provide nothing together), `combination_below_floor` (synergy
under `--combination-synergy-floor`), `combination_incomplete` (the answer
lacked a name, a synergy or enough of the candidate's concepts),
`combination_failed` (the call failed), and `combination_folded` (the answer
named exactly the concepts of a combination that was kept, which the detail
names). A combination that shipped joining fewer concepts than its candidate
is listed apart (`combination_narrowed`). `review <scan-id> --why <candidate>`
explains one by its members joined with `+`, as `held` names it, and
`held <scan-id> --set <ref>=wrong` records that a candidate should have been a
combination. When every candidate a run found was asked before, `combine`
leads with `held <scan-id>`. When answers were held below the minimum synergy,
`combine` and `held` offer the lower minimum that ships them, computed from the
saved answers, ready to run, counting only answers that run can ship; it ships
them without asking the model again, and works with the model server stopped,
saying what it could not check without it (the model as served and its context
window). The held answer keeps the context window it was asked at, so the
saved question is compared at that window with no server, and a run that asks
the model compares it again at the window it will send.

## A combination's code path says "no static dependency path", or "not known"

**Symptom:** a combination, or a candidate `held` lists, says of a pair of its
concepts "no static dependency path within 3 steps", or "not known: ...", where
you expected the two to be connected.

**Cause:** a code path is a chain of declarations from one concept's code to
the other's, each depending on the next, read from the scan's dependency graph.
"No static dependency path" says only that this graph holds no such chain
within the bound (`--code-path-max-hops`). It does not say the two never meet:
code that meets through a network call, a queue, dependency injection,
reflection or a shared store has no edge in the graph, and neither do two
concepts that both depend on a third (a shared dependency is not a path).
"Not known" says the graph could not answer, with why: a file in a language the
encoder does not read, a file outside the folder scanned, or, for `combine` on a
stored scan, a scan whose tree is not on this machine or that recorded no
commit. A chain found by matching names rather than types says so ("a step
matched by name"); TypeScript and Python are read by pattern, so their steps are
always matched by name, and so is Go code that does not type-check.

**Fix:** none is needed for a pair that meets at run time; the combination is
judged on what the model answered, and the path only adds to a candidate's
graph score. For "not known" on `combine`, keep the scanned folder on this
machine, as a git checkout holding the commit each scan read. `combine` checks
each commit out into a temporary folder and never changes your repository.
`combine --workspace <folder>` reads that folder as it is now instead. The run
summary and `combine` count the candidates asked about by their paths
(`combination_paths` in `summary.json` and `--json`).

## The status line, the status file, and stale runs

**Symptom: timestamped lines instead of a status line at the bottom.** The live
status line runs only when both stdin and stderr are a terminal, `TERM` is not
`dumb`, and neither a coding agent nor CI is detected; everywhere else a scan
prints a line per stage and a heartbeat every 30 seconds instead. `--progress
live` forces the status line on a terminal; `--progress static` keeps it
without motion. Each of those lines starts with the time since the run began,
always as `[H:MM:SS]` (`[0:59:59]`, then `[1:00:00]`).

**Symptom: discovery's step count and its calls differ.** Discovery's stage
says both, "Pass 1 discovery (137 batches, 144 calls)": its steps are batches,
and a file read in parts, or a batch whose files take more than one call, makes
more calls than batches. The time left is counted in calls, and a batch the
cache answered counts its calls as done, so it reaches zero when the stage
does.

**Symptom: "model reload: ... was loaded again" while a scan runs.** Something
unloaded the model under the run; "The scan is slow" above says what, and what
the stage's time left does then.

**Symptom: the terminal behaves oddly after a scan was killed.** A scan killed
with `kill -9`, or one that crashed, cannot restore the terminal it was drawing
on. Type `reset` and press Enter. A normal finish, a failure and Ctrl+C all
restore it.

**Symptom: `status` says a run is stale.** Its process is no longer running, or
its status file has not been updated for three heartbeats (30 seconds), so its
`running` state is not true. The run's log (`status` prints its path) holds the
last thing it wrote.

**Symptom: no progress in the tab or taskbar.** It is sent only to terminals
known to show it (Windows Terminal, ConEmu, Ghostty, iTerm2), and never inside
tmux, which does not pass it on.

**Symptom: `status --wait` returned at once, with an earlier scan's result.**
Without a run id it waits on the most recent run when it starts, and a scan
started a moment before may not have recorded its run yet (an interactive scan
records it after its last question). Pass the run id, which the scan prints on
its first line, to wait on that scan and no other.

**Symptom: `::stop-commands::` lines in a GitHub Actions log.** A line the
runner could have read as a workflow command (one starting with `::`, typically
text a model or the scanned repository wrote) is printed between a
`::stop-commands::` line and a matching end line, so the runner shows it and
does not act on it. `##[` in the output appears as `#\u0023[` for the same
reason; inside JSON that is the same text.

**Symptom: I cancelled a scan; what did it keep?** Its last line says. On a
scan sending one request at a time to a server on this machine (the default),
discovery's answers are kept in this machine's cache as they arrive, and the
line names how many and the command that reuses them: running it sends only the
requests not answered yet. A `--multi-model` scan keeps each file's extraction
the same way. With several requests in flight (a remote server's default) or
`--two-phase`, the cache is off, and the line says nothing is kept and why. `status <run-id>`
shows the same, and offers the command as a step.

**Colour:** any non-empty `NO_COLOR` turns colour off.

## Cloud costs more than expected

**Symptom:** a remote scan on a premium model runs up a bill.

**Cause:** premium remote models are priced per token, and input-cost caching is
not yet enabled, so large repositories re-send a lot of context.

**Fix:** see what a run will take before it starts: `scan --dry-run` prices
each read stage by stage, `combine --dry-run` and `patterns --dry-run` count
and price Passes 3 and 5 over a stored scan, `models --workspace <folder>` gives
each profile's time for the repository, and `scan --time-budget 2h` reads the
largest share that fits. Start with a lower-cost model from the shortlist
(`concept-scanner models --cloud`), scan a smaller target first to gauge cost,
and prefer local Ollama (free) for proprietary or exploratory work. A remote
scan prints its estimated cost before it spends (`scan --dry-run` shows it
without spending anything), and `BUDGET_PER_OP`, `BUDGET_DAILY` or
`BUDGET_MONTHLY` stop a run at a ceiling you set; see PROVIDERS.md, "Cost
before a scan, and spend ceilings".

**"the spend ceiling for this run was reached":** a ceiling you set was
reached, and no further model call was sent. Raise the variable the message
names, or unset it (or set it to 0) for no ceiling.

**"Estimated cost: not known (... has no listed price)":** the model is not on
the shortlist, so there is no price to estimate with. Its calls still count
toward a ceiling you set when the endpoint reports what each one cost; a call
with neither a listed price nor a reported cost is not counted, the run says so
once, and the running cost on the status line then ends in `+` (`~$0.04+`). The
scan's own cost is then `null`, and its cost line says unknown. A call that
read and wrote nothing, such as one the endpoint rejected, costs 0 whatever its
model, so it alone never makes the cost unknown.

**"served by: the endpoint reported that N upstreams served <model>'s
calls"**: an aggregating endpoint sent one model's calls to more than one
provider, which may run it at different precisions, so this scan's answers may
not all come from one configuration. `models.json` beside the scan lists them,
and each call's row in the run's `calls.jsonl` names its own. Pin one with
`CS_REMOTE_EXTRA_BODY` (see PROVIDERS.md, "Cost before a scan, and spend
ceilings").

**The cost line says "not billed per token"** for a run on Ollama, wherever it
runs ("Ollama, not billed per token"), or on an OpenAI-compatible server at a
loopback address ("an OpenAI-compatible server on this machine, not billed per
token"): such a run is never priced. Earlier versions said "on this machine,
free", also of an Ollama server on another machine.
A priced run's line says "reported or listed prices": a cost the endpoint
reported for a call where it gave one, else the shortlist's price.

**"BUDGET_DAILY is "...", which is not an amount"** (or `BUDGET_PER_OP`,
`BUDGET_MONTHLY`): the variable must be a non-negative number of US dollars.
Fix it or unset it.

## Semantic batching skipped / "Avenue B skipped"

**Symptom:** the scan log says "Avenue B skipped" or semantic batching did not
run, and you expected it to.

**Cause:** Avenue B (PBD-guided semantic batching) requires go-pbd to encode the
language of the files the scan reads. Every build encodes Go, TypeScript, Python
and Markdown, TypeScript and Python read by pattern, so a release binary, the
app, the installer, the container image and the Action encode what a build with
C (cgo) encodes. Up to 3.0.0 a binary built without C batched TypeScript and
Python by size only; if a release binary of that version skipped Avenue B on
such a repository, that was why, and a newer release groups them.
`concept-scanner version --json` lists the languages a binary encodes
(`semantic_batching.languages`). If the repository contains only languages no
build encodes (Rust, Zig, C, Java, etc.) or if encoding fails (parse errors,
empty workspace), Avenue B skips. The scan's Avenue B line says which of these it
was: Go files under no `go.mod`, no code or document the encoder reads, code
with no semantic encoder (the files, by extension and count), or a failed or
empty encode in every project. Each file is read with its nearest enclosing
project (the closest folder above it holding a project file for its
language), so a repository with several projects, at any depth and in any
number of languages, is grouped project by project. When Avenue B runs, its
line names each language it read by pattern (`(TypeScript, read by
pattern)`), and the run's `summary.json` lists every language it read
(`semantic_batching`).

**Why it is not an error:** Avenue A (size-based batching) still runs and
produces concepts. Avenue B is additive; skipping it means you get the same
results as before semantic batching existed. No action is needed unless you
expected Avenue B to find cross-file mechanisms in a supported-language repo.

**Fix (if unexpected):** check that the repository contains files in a
language `concept-scanner version --json` lists under
`semantic_batching.languages`. If it does and Avenue B still skips, the files
may have parse errors. Run `go-pbd encode .` directly in the workspace to see
the underlying failure.

## A concept has no lines (`start_line` is `null`)

**Symptom:** a concept's `location.start_line` and `end_line` are `null`, or the
scan's `lines:` line says some concepts are without lines.

**Cause:** a concept's lines are the lines of the declarations its own text
names in the file it cites, read after every model call; no model writes them.
The lines section of `grounding.json` beside the scan gives each concept's
reason (`without_lines`):

- **`no_declaration`**: the concept's summary, technical approach, mechanism
  evidence and components name none of the file's declarations by its exact
  name. A plain word found only in the concept's name does not count (a concept
  called "Split cache" does not name `type Split`), and a name starting with two
  underscores (`__init__`) never does.
- **`other_language`**: the file is in a language other than Go, TypeScript,
  JavaScript and Python.
- **`no_file`**, **`not_collected`**, **`not_read`**: the concept cites no file,
  a file the scan did not collect (an `--exclude`, `--only` or a folder rule
  left it out), or one that could not be read.
- **`over_read_cap`**: the file is larger than the read cap (100 KB).
- **`does_not_parse`**: a Go file that does not parse.

A concept naming declarations more than 200 lines apart is given the lines of the
first function or method it names (`chosen: first_function`), or of its first
declaration when it names none (`chosen: first_declaration`), rather than none;
`--lines-max-span` changes
that limit. A range a model wrote anyway is discarded, and counted in
`line_ranges_zeroed`.

**Fix:** none is needed: `null` means the scan could not tie the concept to
particular lines, and its file is still its location. Lines are derived when a
scan (or `locate`, for the concepts it moves) runs, so a later correction to a
concept's text does not change them.

## The authorship line says concepts carry no contributors

**Symptom:** the scan's `authorship:` line (the summary's **Authorship** row)
says few or none of its shipped concepts carry contributors from git blame.

**Cause:** contributors come from `git blame` over the lines of the
declarations a concept's own text names, at the commit the scan recorded when
it started. The line names why the rest carry none, with a count for each
cause (`summary.json`'s authorship counts carry each as `without_<cause>`):

- **a reason the concept has no lines** (`no declaration`, `other language`,
  `no file`, `not collected`, `over read cap`, ...): there is nothing to blame;
  the section above explains each.
- **`outside git`**: the scanned folder is not in a git work tree.
- **`blame failed`**: `git blame` could not run on the file at the scan's
  commit, or named nobody: the file was added or moved after that commit, or
  the clone is shallow and does not hold its history.
- **`not attributed`**: attribution never read the concept (a documentation
  concept the result carries as context).

**Fix:** commit the files before scanning, and scan a full clone (`git fetch
--unshallow` turns a shallow one into one) rather than a shallow one. A concept
with no lines carries contributors once its text names a declaration in its
file.

## `show --open` does not open the file

**Symptom:** `show <scan-id> <concept-id> --open` (or the window's **Open in
editor**) says the concept "is not opened", or the button is not shown, or it
says it opened the file and no editor appears.

**Cause and fix**, by what it says:

- **"has no text editor this program opens a file with unless one is saved"**:
  on Linux there is no system text editor that cannot run what it opens, so save
  one: `concept-scanner init --editor <program> --editor '{file}'` (see the
  README's "Opening a concept's code" for VS Code, gvim and JetBrains), or open
  the link instead with `--web`.
- **"read a repository by its URL and keeps no copy of its code"**: the scan
  cloned the repository and removed the clone; use `--web`, or scan a local
  checkout.
- **"this machine has no record of writing it"**: the scan's data folder is
  inside a git repository (the container and the Action keep it in the scanned
  repository), and the record naming the folder the scan read was not written by
  this machine, so nothing it names is opened. Scan again here, or keep the data
  folder outside the repository (`DATA_DIR`).
- **"is outside the repository the scan read"** or **"no longer in the
  repository"**: the concept's file is not there to open; `review` and `show`
  still say where the scan found it.
- **"is not a source or documentation file a scan reads"**: only the kinds of
  file a scan collects are opened, never an application or a script launcher
  (`.app`, `.command`, `.exe`).
- **It says it opened the file, and no editor appears**: the saved editor runs
  inside a terminal (vim, nano), and `--open` starts it in the background with
  no terminal, so it has nowhere to show the file. Save one that opens a window
  of its own, such as `gvim` (MacVim's `mvim` on macOS):
  `concept-scanner init --editor gvim --editor '+{line}' --editor '{file}'`.

`show` without a flag prints the path and the link, so you can open either
yourself.

## "Tests: 0 of N" / `tests.json` pairs nothing

**Symptom:** the scan's Tests line says few or none of its concepts are
exercised by tests, in a repository that has tests.

**Cause:** pairing is deliberately narrow, and `tests.json` says which limit
applied to each concept:

- **The language is not one pairing reads.** Pairing reads Go and Python; the
  Tests line says how many concepts are in other languages
  (`unsupported_language` in `tests.json`). TypeScript and JavaScript are not
  paired: measured, their pairing missed too many of the tests that exercise
  the code. Go reads only the `_test.go` files in the concept's own folder;
  Python also reads any test in the repository that imports the module.
- **The tests are not beside the code.** Pairing reads the `_test.go` files in
  the concept's own directory. An integration suite elsewhere is not seen
  (`no_tests` counts concepts with none found).
- **The concept's file declares nothing** a test could use (`no_declarations`).
  Every concept is paired against its whole file (`file_level`), with the tests
  of the declarations its own text names ranked first; no line range is read.
- **The file's only names are used by most of the directory's tests.** Such a
  name cannot tell one test from another, so it is not used unless it is the
  file's only name; it is listed under the concept's `common_names`.
- **A file is over the read cap** (100 KB). It is skipped and counted, never
  read cut short: `too_large` for a concept's own file, `test_files_too_large`
  for a test file. `test_files_unreadable` counts test files that did not parse.
- **The concept has no file at all** (`no_file`), which happens when the model
  named none and looking for its file was skipped, or found no file holding its
  terms (such a concept ships with its location unconfirmed).

**Fix:** none is needed for a correct "0": it means no test in the concept's
directory uses the code in its file. If you expected a pairing, read the
concept's entry in `tests.json`: `range_names` are the declarations of its
file, `described_names` the ones its text names, and each paired test lists the
names it was paired on.

The Tests line, and the line the pairing stage ends with, close with the
`--tests` mode the scan ran with: under `--tests off`, the default, pairing is
the model-free step above and no model reads a test, so a stage that took no
time has done all it was asked to.

## `--tests evidence`: properties rejected, or "none of the answers could be read"

**Symptom:** `tests.json` lists properties under `rejected`, or the Tests line
says none of the answers about what the tests assert could be read.

**Cause:** a property is kept only when its quote is found, character for
character up to whitespace, in the test's name, a failure message reported on
the test's own `t`, the condition guarding one, or a case label the test prints
and does not pass to the code under test. Each rejection carries its cause:
`outside_asserting_region` (the quote is in the test, but in its setup data,
which is never evidence), `not_in_test` (the quote is not in that test),
`statement_repeats_setup` (the quote is genuine, but the statement repeats a
phrase found only in the test's setup data), `test_not_paired` (the model named
a test that was not sent), `quote_too_short`, or `no_statement`. "None could be read" means every call
failed or returned an answer that did not parse; the run log has a line for
each.

**Fix:** rejections are the check working, not a fault: a model that
paraphrases instead of quoting gets those properties rejected by design. If
every answer was unreadable,
check the model server as for any failed call; the scan's concepts are
unaffected either way.

## "Pass 5: 1 combination answer was one object where a list was asked"

**Symptom:** a scan with `--patterns`, or `patterns`, prints this note in its
closing lines and its notice, and finds one pattern at most.

**Cause:** Pass 5 asks the model for a list of combinations of the concepts it
judged load-bearing, in the shape `{"combinations": [...]}`. The model answered
with one combination anyway, where a list was asked. That one is kept, and read
like any other, but the model may have found others it did not name, so the run
says so rather than reading as complete. Before the request stated the shape,
`qwen3-coder:30b` answered this way on every run measured; with it stated, it
answered with a list.

**Fix:** run `patterns <scan-id> --workspace <path>` again, which asks again
over the stored scan without scanning; a model that answers with a list there
gives every combination it found. Each completed run's patterns replace the
last run's. A run whose combination call fails, or whose answer cannot be read,
exits with an error and keeps the patterns the scan already had.

## "License check incomplete" / "manifest(s) could not be analyzed"

**Symptom:** the scan summary's `License:` line says `License check incomplete`,
followed by `the go command was not found on PATH, so the go project at go.mod
was not analyzed`, by `this build's license analysis reads go and node
projects, not rust, so the rust project at Cargo.toml was not analyzed` (or
another ecosystem and manifest), or by `N manifest(s) could not be analyzed
(dependency_map.errors holds why)`.

**Cause:** license analysis reads each project the scan's files belong to, in
its own folder. For a Go module it asks the `go` command to list the packages
the module depends on, then reads each dependency's license file. It cannot
when `go` is not on your PATH (the container image and the GitHub Action do not
include it), when the module's dependencies cannot be downloaded (offline, or a
private module without credentials), or when its packages do not load. For a
Node package, the cause is an unreadable `package.json` or lockfile. A project
of any other ecosystem the scanner recognizes by its manifest (Python, Rust,
PHP, Maven, R, Ruby, CocoaPods, Bower) is not read by this build at all, and is
named rather than counted as clean.

**What it affects:** only the license findings. Concepts are found and reported
as usual; a concept whose project was not analyzed carries `"license_risks":
null`, where one that was analyzed and found nothing carries `[]`.

**Fix:** for Go, run the scan where `go` is installed and can fetch the
module's dependencies (running `go mod download` in the module first confirms
that), and read `dependency_map.errors` in the `--json` output for the exact
failure. For an ecosystem this build does not read there is no fix in this
build; the line names it so it is not read as a clean result.

## "no --primary-model given, and the model registry has no default"

**Symptom:** a remote scan (or `combine`, `locate`, `patterns`, `figure draw`)
stops before any model call with this message, or the same one naming
`--secondary-model`, and exits 1.

**Cause:** the default primary model and the default Pass 2 grader are taken
from the model registry for your endpoint's own catalog, and the registry
lists them for OpenRouter only. On any other endpoint the run will not guess
a model name that catalog may not have.

**Fix:** pass `--primary-model <id>` and `--secondary-model <id>` with model
ids from your provider's catalog, choosing a secondary other than the primary
so the scan does not grade its own output. The primary can be saved once with
`concept-scanner init --provider openai-compatible --base-url <url> --model <id>`;
the secondary is passed on each run.

## "CS_REMOTE_EXTRA_BODY: has no entry for model ... and no "*" entry"

**Symptom:** a remote scan (or another command that calls a model) stops
before any model call with this message and exits 1, naming each model and the
option that chose it.

**Cause:** `CS_REMOTE_EXTRA_BODY` is set and names some of the models this run
calls but not this one, so its requests would go out without the routing the
setting exists to fix. With no `--draft-model`, a run against an endpoint off
this machine drafts with that catalog's default drafting model, so the setting
must name that model too.

**Fix:** add an entry for the model (or a `"*"` entry for every model without
its own), or choose another model with the option the message names.

## The API key is not being picked up (remote provider)

**Symptom:** a remote scan fails to authenticate, or is refused before it
starts with `no API key for <provider> at <address>`.

**Cause:** the key is read from an environment variable matched to the endpoint's
host, or else from the key saved for exactly that endpoint's host, never from a
flag. A key in `.env.local` is not read: a file in a cloned repository must not
be able to put its own key in front of yours. With no key found, a run on the
address of a provider this program lists (OpenRouter, OpenAI, Anthropic, Gemini)
is refused before anything is sent, since each refuses a request without one; a
run on any other address, which may be a server you run without keys, is sent
with a warning.

**Fix:** save it once for the endpoint you use: `concept-scanner init --with-key`
saves it for the endpoint already saved with `init`, and `concept-scanner init
--provider openai-compatible --base-url <url> --with-key` saves the endpoint and
its key together, making that endpoint the saved provider (add `--model <id>` to
keep a model with it). Either reads the key from stdin, hidden at a terminal,
and `init --json` shows which hosts have one, by their last four characters.
After a 401, the run's next step saves the key for the endpoint the run sent
to: `init --with-key` when that is the saved endpoint, and otherwise the second
form for the run's own address, with `--model` when the run named its model
with `--primary-model`. An address holding a user, a password or a key is not
repeated in that step; you type it. Or
export the correct variable
for your endpoint (see the key-resolution table in [PROVIDERS.md](providers.md))
in the same shell that runs the scan; confirm it with `printenv <VAR_NAME>`. A
saved key is for one host: an endpoint with another host or port needs its own.
Keys are never accepted as command-line flags, by design. If the run says
`credentials.json cannot be read`, the file is damaged; it was left as it is so
no key in it is lost: fix or delete it, then save the key again. A request the
endpoint rejects for its key (HTTP 401 or 403) is not sent again.

## "--base-url carries the query parameter ..."

**Cause:** the address has a parameter whose name reads as a key (`key=`,
`api_key=`, `access_token=`, `sig=` and similar), and a key in an address
reaches shell history, logs and printed steps. The run refused before anything
was sent or saved, and printed the parameter's name but never its value.

**Fix:** remove the parameter from the address, and give the key in the
environment or save it with `concept-scanner init --provider openai-compatible
--base-url '<address without it>' --with-key`, which reads it from stdin. If
the refused address was the saved one, that same `init` replaces it. A
parameter whose name only looks like a key (`sort_key=`) is refused too; an
endpoint that needs one cannot be used as typed.

## A source that holds other people's words: the preview, or a refusal before anything is sent

A scan of a Google Drive folder, a Slack channel or a Discord channel, or a command
run later on one, refuses rather than send its text off this machine unaccepted.

- **"the run would send its blurred text ... to ..., which is not this machine".**
  Read the whole text in the file the message names, under
  `~/.concept-scanner/previews/`, which only your account can read. If you accept
  it, type the scan again with `--accept-preview <digest>`, which the message gives
  in full; no step runs it for you. A run whose text, server or models differ (a
  `--primary-model` changed, a model added) has a digest of its own and is asked
  again. `--redact` chooses fewer classes; `--redact none` blurs nothing and is
  asked about the same way.
- **"... on this machine, which runs <model> on <host>".** The Ollama server here
  sends that model's requests to another machine (a cloud model, after `ollama
  signin`), so the text is blurred and previewed as for a server elsewhere. Choose a
  model `ollama show <model>` reports without a remote host to read the text as it
  is.
- **"this source holds other people's words: the model server at ... runs a model
  of this run on another machine, so nothing was sent to it".** A model chosen
  after the scan's gate asked about the models (on the models screen) is one the
  server runs elsewhere. Run the scan again, whose gate asks about every model
  first, or choose another model.
- **"--redact and --accept-preview apply only to a source whose text leaves this
  machine".** The server on this machine runs each of the run's models itself, so
  nothing is blurred: drop both flags. "--redact holds an empty name" is a
  trailing comma or `--redact=` with nothing after it.
- **"scan ... was read from a source that holds other people's words, and combine
  would send ...".** `combine`, `locate`, `patterns` and `figure draw` send a stored
  scan of such a source off this machine only to the server and models its preview
  was accepted for, and the files under `--workspace` only while they are still the
  text accepted (a later fetch of the source writes them as the source wrote them).
  Run the command on this machine, or scan the source again sending to that server,
  through its preview, and run the command on that scan.
- **"another run (process N) is reading this source's fetched copy".** Two scans of
  one such source at once are refused, since the gate rewrites the fetched copy in
  place. Wait for the other to end (`concept-scanner status`), then run this one
  again. If no scan is running as that process, remove the lock file the message
  names.

## "--local-only: the model server at ... runs a model of this run on another machine"

**Cause:** the local Ollama said it forwards that model to another machine
(its `remote_host`, as for a cloud model after `ollama signin`), so the code
would leave this machine. Nothing was sent to it.

**Fix:** choose a model that `ollama show <model>` reports without a remote
host, or run without `--local-only` if the code may go to the host the message
names. If the message says the server revealed it only in an answer, that one
request's prompt did leave the machine, and no further request was sent.

## "N documents of the M given were not read", or `upload add` refused a document

A scan of `documents:<path>`, and `upload add`, name every document they did not
read and why; `source.json` beside the scan lists them all.

- **"it has no text layer"**: the PDF's pages are images, as a scanned page is.
  This program reads only text a PDF holds and recognises no text from an image.
  Export the document again as a PDF with text (most scanners and office
  programs can, under a name such as "searchable PDF"), or as Word or text.
- **"its text layer is not readable"**: the PDF holds text, but too few of its
  characters are letters (`document-min-letter-share`, 0.30), which is what a
  font that does not map its glyphs to characters gives. Export it again, or
  lower the share with `--document-min-letter-share` if the text is right.
- **"a kind this program does not read"**: it reads `.md`, `.markdown`, `.txt`,
  `.text`, `.pdf` and `.docx`. Save a spreadsheet, a legacy `.doc` or a web page
  as one of those first.
- **"over the ... one document may be (document-max-bytes)"**, "**passed ...
  bytes, the most kept**" (`document-max-text`), "**declares N pages**"
  (`document-max-pages`) or "**its body is ... over the ...**"
  (`document-max-part-bytes`): a bound held. Each is a setting: give the flag
  for one run, or save it with `init`.
- **"reading it took longer than ... (document-read-timeout)"** or "**needed
  more than ... MiB of memory (document-read-memory)**": the process reading
  that document was stopped. An honest document reads in well under a second;
  raise the bound for one run if yours is very large, and otherwise treat the
  file as damaged.
- **"reading it nested deeper than the ... MiB of stack"**: the document nests
  its parts deeper than any honest one does, the shape of a file built to
  overflow its reader; that process ended, and the scan went on.
- **"the process reading it ended without an answer"**: the reader crashed on
  the file, which it reads in a process of its own so the scan goes on. The
  reason quotes why; open the document and save it again.
- **"it could not be read: permission denied"** or **"a folder that could not
  be read"**: this program may not open that file or list that folder. The
  rest of the folder was read. Give your account read access to it, or copy
  the document elsewhere.
- **"its text would be written to ..., which is the folder's own ..."**: two
  documents would be read under one name (`notes.pdf` is read as
  `notes.pdf.md`, which your own `notes.pdf.md` keeps). Rename one of them.
  `upload add` refuses such a document rather than keep one a scan would not
  read.
- **"a hidden file"**, **"a hidden folder"** or **"a link, which is not
  followed"**: a name starting with a dot is skipped, and no link is followed.
  Copy the document itself into the folder.

## "symlink escapes repository"

**Symptom:** the scan fails with `symlink escapes repository: <path> -> <target>`.

**Cause:** the repository contains a symlink that points outside the repository
root. By default, the scanner rejects these as a security measure (a cloned
repository should not be able to read files outside itself).

**Fix:** if the symlink is legitimate (for example, pointing to a shared corpus
or federated artifacts), pass `--allow-external-symlinks` to skip the check:

```bash
concept-scanner scan ./my-project --allow-external-symlinks
```

This flag is honored for local repositories only; remote clones always enforce
the symlink boundary for security.

## `update` did not install the new release

**Symptom:** `concept-scanner update` reports a newer release and then installs
nothing, or stops with a reason. Whatever the reason, the copy you ran is left
exactly as it was.

**Causes and fixes, by the message:**

- **"Nothing was installed, because ..."**: it only installs after you answer
  yes at a prompt, and it does not prompt in a pipe, a script, CI, or a coding
  agent's terminal (the message names which). Run it yourself in a terminal.
  `update --json` always checks without installing.
- **"this copy runs from the container image"**: pull the new image instead,
  `docker pull ghcr.io/obviously-not/concept-scanner:v5` (the `update` step
  names the newest release's major). A GitHub Action on
  `Obviously-Not/concept-scanner-public@v5` runs the newest 4.x image already.
- **"cannot write beside ..."**: the folder holding the binary is not writable
  by you, which `update` now finds before downloading anything. It never asks
  for elevated rights; reinstall with the install script (the command it
  prints), which puts the program in a folder you own so later updates work.
- **"carries no release-signing key"**: a development build, or a release from
  before the updater existed, has nothing to verify with. Download the release
  by hand once; later releases can then update themselves.
- **"does not verify", "does not match its checksum", or "reports version"**:
  the release failed a check a genuine release always passes, so nothing from it
  was installed. Please report it privately (see [SECURITY.md](../SECURITY.md))
  rather than downloading that release by hand.
- **"returned N bytes where the release lists M"**: what arrived was not the
  file. A corporate proxy or a captive portal answering with its own page, or a
  dropped connection, is the usual cause; this is a network problem, not a
  problem with the release. Try again, or from another network.
- **"GitHub's limit on requests from this network without signing in is used
  up"**: GitHub allows 60 such requests an hour per network address, and
  everyone behind one office address shares them. It says when the limit
  resets; check again after that.
- **"could not reach the releases page"**: the check needs `api.github.com`,
  `github.com` and `release-assets.githubusercontent.com` (where GitHub serves
  release downloads); a firewall that allows only `github.com` blocks the
  download.

## A scan says a newer version is available

You said yes, after a scan, to letting scans check for a newer release. It
checks at most once a day, sends one request to GitHub's public releases page,
and only ever tells you: installing is still `concept-scanner update` and your
yes. To stop it, `concept-scanner update --auto-check off`; to start it again,
`--auto-check on`. The setting lives in `~/.concept-scanner/settings.json`, in
your home folder and nowhere else, so a repository you scan cannot change it.

## A re-read characterized again a concept whose file had not changed

A re-read of changes (`--changed`) re-runs each discovery call that held a changed
file, so it finds again the concepts of the files beside it. Such a concept keeps
the characterization an earlier pass of the scan history gave it, with no model
call, only when all of these hold: its file has not changed since that pass; it is
the same finding (the same file, and the same name or the same code symbols
named); that earlier answer was complete, scored its technical distinctiveness,
and has not been changed since (by `combine --workspace`, or a correction); and
the drafting model, the model as
served (its digest, the server's version and address), the request's settings
(its output budget, a think setting), the prompts as this version builds them
around the text they carry (the file, or the part of it the request carries, with
a test's data masked), and the file's content are what that pass used. The scan's
characterization stage prints how many it carried and, when a concept with such a
copy was asked again, why; one whose file, and the part of it discovery read the
concept from, are too long for the drafting model's window is sent nothing, and
the stage says so apart.

So a pass run with another `--draft-model`, against another server, after a model
was pulled again, with another output budget or prompt setting, after an
upgrade that changed a prompt or how a file's text is put into one, or once a
large file that was sent whole is sent as a part (this machine's recorded calls
decide how much of it fits) asks again. A pass made by a version before this
behaviour recorded nothing to carry by, so the first re-read after an upgrade
asks again. `--two-phase` never carries. Each carried concept names its earlier
copy in `union.json` (`characterized_by`).

## A renamed file's concepts were retired instead of following it

A re-read of changes (`--changed`) follows a file that MOVED and keeps its concepts, but
only where git can see that it moved. It needs the commit the earlier scan
recorded to be in the history of the checkout you are scanning now.

When git can see it, a file renamed with its content unchanged keeps its
concepts' answers and nothing is sent for it, in that pass and every later one;
the scan prints a line naming the files it kept that way, and `review` shows
each such concept as MOVED, at the path the file has now. Give
`--rerun-pure-renames 1` (or save it with `concept-scanner init
--rerun-pure-renames 1`) to re-run the discovery calls that held them instead.
A renamed file that was also edited is re-read like any changed file.

**"--changed: the only change since the last pass is N file(s) renamed with
their content unchanged ... so there is nothing to re-read".** That is the
default above, refusing a pass that would send nothing. The next pass that runs
carries the move; `--rerun-pure-renames 1` re-runs them now.

A fresh shallow clone does not have it, which is the normal case on a remote
scan: the clone has its own history and nothing in common with the earlier
scan's. When that happens `arc.json`'s `renamed_note` says NOT COVERED and
names the commit it could not find, and the move reads as one file deleted and
one added, so the old path's concepts retire and the new path is simply unread.

This is not approximated: guessing a rename from how similar two files are
would put a concept on a file nobody showed the scanner. If you want renames
followed, scan a checkout that holds both commits (a local clone, or a clone
with enough depth to reach the earlier scan's commit).

## A concept shows STALE or RETIRED and I cannot export it

You can. `export` names the state in its notice and proceeds.

Both states are disclosures about a concept's EVIDENCE, not verdicts on
whether the mechanism exists. STALE means the file changed since the pass that
found the concept and nothing has re-asked what the file now does, or a later
pass re-read it and did not find the concept again while its symbols still
resolve; the notice shows the two content hashes so you can see what changed. A
concept a later pass re-read and found again is current. RETIRED means the
symbols its description names are no longer in the file it cites, and it lists
them; a concept naming no code symbol is retired when a re-read of its file did
not find it again, since nothing else can check it.

A retired concept is kept, never deleted, and returns to current by itself if
a later change puts those symbols back, because every run recomputes the state
from the content rather than storing a verdict.

## Scans I ran before are missing

Scans are kept in `~/.concept-scanner/data`, whatever folder you run the
command from. Versions before this one kept them in a `data` folder in the
directory you ran from, and that folder is not read any more. Copy it across
with `cp -R data/. ~/.concept-scanner/data/` (then delete the old folder if you
like), or keep using it by running with `DATA_DIR=./data`. A scan from the
container image or the GitHub Action is still in the scanned repository's
`data` folder: point `DATA_DIR` at it to read it.

## A scan stored by an earlier version

A scan is stored with the version of every record in it: the scan itself, each
concept and combination, and the records beside it (what was held back, the
coverage and file-set records, the run summary and the other disclosures).

**It is read whatever version stored it.** `review`, `held`, `show`, `figure`
and `export`, and the window, open a scan an earlier version stored. `review`
with no scan id lists it with a note saying which record is at which version,
and its review opens with the same line. What that version did not record is
shown as not recorded, and a figure it did record keeps the meaning that
version gave it. A decision you make is written into the scan at the version
it was stored at: nothing is converted, and nothing is stamped with a version
it was not written at. A repository's saved setup (its purpose, pins and
drops) is read the same way, whichever version saved it.

**"is version X, and this command works on a scan stored at Y".** A command
that computes over a scan needs its records at this version: `combine`,
`patterns`, `locate`, a read of more files with `--after`, and a judgment
recorded with `held --set`. It refuses for itself alone, naming the record, and
the scan stays readable as it is.

**Fix, for those commands:** scan the repository again. The refusal's first
step is that scan, built from the path and flags the stored scan recorded, less
any flag this version does not have, which the step leaves out with its value
and names in its reason.

## `review` showed fewer concepts than my scans found

Give `review` the id of your FIRST scan in a scan history, not the latest. From the
root it reviews every pass that continued it and says so in its header: `union
of 3 passes, 41 concepts`. From a later pass's id it reviews that pass alone if
no pass continued it, and otherwise what the passes after it hold, which
includes the passes before it.

Two reads of more files after one scan are two branches, and the root's review
reads both.
A concept found more than once, on two branches or by a later pass that re-read
its file, is shown once and its other records are listed as shared: the same
file, and the same name or the same two or more code symbols named in its
description, so a concept a model renamed between passes is still one. A pass the review leaves out is named under NOT
SHOWN with why: no union record includes it, its concepts cannot be loaded, or
they are concepts that pass does not ship (a pass's documentation concepts in a
repository with code are not shipped, so they are not reviewed).

If the header says INCOMPLETE, a concept in the union could not be loaded from
the store and is named rather than left out silently. That usually means a
scan directory was moved or partly deleted; the other members still review.

## The window

**It opened on another port.** The window uses port 7226, and when another
program holds it the window takes the next free one and says so. Nothing is
wrong; the address in the browser is the one to use. To choose the port
yourself, `concept-scanner ui --port <number>`.

**"This page needs to be opened again."** The page in your browser no longer
holds the window's secret: a bookmark, a tab left over from a window you quit,
a private window, or cleared site data. Open Concept Scanner again, or run
`concept-scanner ui`; it opens a fresh page. The address it opens carries a
code that works once, within a minute, so a copied address does not open a
second page.

**"The window has stopped."** It was quit, from its own Quit, by
`concept-scanner ui --stop`, on its own once no browser tab had shown it for
the closed-tab wait (30 seconds unless you changed `closed-tab-wait` in
Settings), or by restarting the computer. It never quits on its own while a
command that can change something is running. Open it again the same way you
opened it.

**Quit, or `ui --stop`, says commands are still running.** The window will not
quit under a command that can change something: a scan, a save, a review
decision or an export. Stop the scan from the Running screen, or wait for it to
finish, then quit. Commands that only read, including the ones the window runs
to fill its own screens, never keep it open; they are stopped with it.

**"a window is serving on port N and this account has no record of it."** A
window from another account, or one whose record in `~/.concept-scanner/ui.json`
was deleted, holds the port. Quit it from its own page, or open this one on
another port with `--port`.

**Nothing opens, or "the window did not start."** The window's own output is in
`~/.concept-scanner/ui.log`; the last lines name the cause. If
`~/.concept-scanner/ui.json` cannot be read and no window is open, delete it.

**Install says "running from its disk image, which cannot be updated."** On a
Mac, drag Concept Scanner from the disk image to your Applications folder,
eject the image, and open it from Applications; updates replace it there.

**Uninstalling kept my scans.** On purpose. Removing the app (dragging it to
the Trash on a Mac, or Windows' Installed apps) removes the program and leaves
`~/.concept-scanner`, which holds your settings, saved keys and scans. Delete
that folder too if you want them gone.

## Installing

**`concept-scanner: command not found` after the install script finished.** The
script added `~/.local/bin` to your PATH for new terminals. Open a new one, or
run `. ~/.concept-scanner/env` in the current one. If you ran it with
`--no-modify-path`, or it could not write your shell's startup file, add the
line it printed. On Windows, open a new terminal.

**"does not match its checksum, so nothing was installed."** Usually a proxy or
captive portal that answered with its own page; try another network. If it
happens on a network you trust, report it privately (see
[SECURITY.md](../SECURITY.md)).

**"Windows did not run the downloaded program."** Nothing was installed. The
Windows build is signed, so the usual cause is antivirus software, or a policy
your organization sets (App Control, or Smart App Control on a managed PC). A
brand-new signature can also start without SmartScreen reputation and draw a
warning until it builds. Please report it, with the message, on the issue
tracker; meanwhile the container image (or WSL) runs the scanner. Turning Smart
App Control off is not something this project asks you to do.

**macOS blocked a binary you downloaded in a browser** ("cannot be opened" or
"Apple could not verify"). The binaries are signed and notarized, but a bare
command-line binary cannot carry its notarization, so macOS asks Apple the first
time it runs: run it from Terminal, while online, rather than double-clicking it
in Finder (which no command-line tool supports). If it is still blocked, System
Settings, Privacy & Security, then Open Anyway, and please report it. The
install script avoids all of this, because a file `curl` downloads is not
marked as from the internet.

**PowerShell says "Method invocation is supported only on core types in this
language mode".** Your organization restricts PowerShell scripts. Install by hand
from the latest release instead (see the README).

**A 429 from `raw.githubusercontent.com`** when fetching the script: GitHub's
limit on anonymous downloads, shared by everyone on your network address. Wait
and retry, or download the script from the public repository in a browser.
