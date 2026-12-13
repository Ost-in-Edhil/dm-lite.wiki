# Install and first run

**What this page is for.** It gets `dmem` onto one machine and runs the setup wizard. This is the quickstart for one person and one or more agents.
**Who reads it.** Anyone starting with dm-lite. To use it as the memory of a product with many users, continue with [Architecture](Architecture) after this page.

## Install

Take the archive for your OS from the [latest release](https://github.com/Ost-in-Edhil/dm-lite/releases). Each archive holds `dmem` plus its native vector library (`libzvec_c_api.*`); they must sit in the same folder.

### Verify the download first

Every release lists, next to each archive, a detached signature `<archive>.minisig`. Check it **before** you unpack or run anything: a later `dmem upgrade` only protects you if the first binary was genuine. Download the archive and its `.minisig` into an empty folder and verify them with the release public key (works with `minisign` or `rsign`):

```
RWQ3iNI4oVlDzaiCJtUwwBiPjx2dcWaDHxh00Pw0lQbluZ1V33c0+gyR
```

```bash
A=dmem-v0.5.4-x86_64-unknown-linux-gnu.tar.gz        # the archive you downloaded
rsign verify -P RWQ3iNI4oVlDzaiCJtUwwBiPjx2dcWaDHxh00Pw0lQbluZ1V33c0+gyR -x $A.minisig $A
# with minisign:  minisign -Vm $A -x $A.minisig -P RWQ3iNI4oVlDzaiCJtUwwBiPjx2dcWaDHxh00Pw0lQbluZ1V33c0+gyR
```

A good archive prints `Signature and comment signature verified` and a trusted comment of the form `file:<archive>`, a TAB, then `version:<x.y.z>`:

```
Signature and comment signature verified
Trusted comment: file:dmem-v0.5.4-x86_64-unknown-linux-gnu.tar.gz	version:0.5.4
```

Check that the file name in the comment is the archive you downloaded and the version is the one you wanted: the signature binds the comment, so a genuine archive renamed to another version fails that check. We ran this with `rsign` on the published 0.5.4 archive (it verified), and again after appending one byte to the archive (`Signature verification failed`). The `minisign` form is the same check; it was not run. **If a release has no `.minisig` next to the archive, do not install it** (the release list at the time of writing showed none for 0.5.6 and 0.5.8). Do the same check for the Windows archive. Then continue.

### Unpack and install

```bash
tar xzf dmem-*-x86_64-unknown-linux-gnu.tar.gz
install -m755 dmem ~/.local/bin/dmem
cp libzvec_c_api.* ~/.local/bin/      # the lib must sit next to the binary
dmem status
```

On Windows: unzip, put `dmem.exe` and `zvec_c_api.dll` in the same folder and add it to PATH.

After the first install, upgrades are checked for you: `dmem upgrade` installs a release only when its signature verifies against that same key, compiled into your binary ([Migrate, upgrade, and build from source](Migrate,-upgrade,-and-build-from-source#keep-it-updated)).

## First run

The download is not code signed for the operating system, so the OS flags it once. Do this only after the signature check above:

- macOS: clear the quarantine flag, `xattr -dr com.apple.quarantine ~/.local/bin/dmem ~/.local/bin/libzvec_c_api.dylib`
- Windows: SmartScreen may warn; pick "More info", then "Run anyway"

The server needs the embedding model. The first run downloads `BAAI/bge-small-en-v1.5` (about 130 MB) from HuggingFace into the standard cache. Check readiness, offline or not, with `dmem doctor` ([Embeddings and recall](Embeddings-and-recall#offline-and-air-gapped-use)). When the model cannot load, dmem does not start.

Then let the wizard set you up:

```bash
dmem setup
```

It detects your agents (Claude Code, Devin, Codex, Hermes, OpenCode, Grok CLI, Claude Desktop), wires the ones you pick (nothing is pre-selected, opt-in only) and seeds a first memory. It also asks your AI's name and your name and sets a default persona plus the generic governance protocols. Nothing personal ships in the binary; the templates are blank skeletons. Wiring a specific agent, or an agent the wizard does not list (Claude Cowork, WorkBuddy), is in [Wiring your agents](Wiring-your-agents).

Save and recall:

```bash
dmem remember "Devin is the Windsurf lineage"
dmem log_decision --title "Bet on zvec" --decision "use zvec as the vector store"
dmem recall "vector store decision"
```

## Where to next

dm-lite is client/server. On one machine the server and client live together (what the quickstart sets up). To run the server on a host and connect from elsewhere, see [Run as a server](Run-as-a-server) and [Run as a client](Run-as-a-client). To give your agents memory, see [Wiring your agents](Wiring-your-agents). The everyday commands are in [Save, recall, and time travel](Save,-recall,-and-time-travel).

Next: [Wiring your agents](Wiring-your-agents), [Save, recall, and time travel](Save,-recall,-and-time-travel).
