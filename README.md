# agent-starter-kit

Ένας έτοιμος φάκελος για να ξεκινήσει η εταιρεία σου να δουλεύει με έναν AI agent, στο Claude Code ή στο Codex. Τον κατεβάζεις, συμπληρώνεις τα κενά και ο agent ξέρει από την πρώτη μέρα ποιος είναι, για ποιον δουλεύει και πού θα βρει τι.

Είναι το πρακτικό κομμάτι των δωρεάν μαθημάτων του [Melias Academy](https://melias.ai/el/academy/). Τα μαθήματα εξηγούν το γιατί, αυτός ο φάκελος είναι το πώς.

## Ξεκίνα σε 3 βήματα

1. **Κατέβασε τον φάκελο.** Πάτα το πράσινο κουμπί **Code** και μετά **Download ZIP**, ή αν ξέρεις git:
   ```text
   git clone https://github.com/melias-ai/agent-starter-kit.git
   ```
2. **Άνοιξε τον φάκελο στο Claude Code ή στο Codex.** Ο φάκελος αυτός είναι το master repo: εκεί «καρφιτσώνεις» τον agent.
3. **Γράψε στον agent:**
   > «διάβασε το AGENTS.md και πες μου τι μπορείς να κάνεις»

Μετά συμπλήρωσε μαζί του τα κενά. Όπου βλέπεις `[συμπλήρωσε: …]`, εκεί λείπει κάτι για τη δική σου εταιρεία. Μπορείς να του πεις «κάνε μου ερωτήσεις και συμπλήρωσε το AGENTS.md και τα αρχεία του gnosi/».

## Τι έχει μέσα

```text
agent-starter-kit/            ← το master repo
├── AGENTS.md                 ← οι πρώτες οδηγίες του agent (το συμπληρώνεις)
├── CLAUDE.md                 ← λέει στο Claude Code να διαβάσει το AGENTS.md
├── gnosi/                    ← το context της εταιρείας
│   ├── etaireia.md           ← ποιοι είμαστε, τι πουλάμε
│   ├── yfos.md               ← το ύφος μας (tone of voice)
│   └── pelates.md            ← τα είδη πελατών μας
├── logistirio/
│   ├── apodeixeis/           ← οι αποδείξεις, ένας υποφάκελος ανά μήνα
│   └── kategories.md         ← οι κατηγορίες εξόδων για το εξοδολόγιο
├── sales/
├── marketing/
├── .claude/skills/exodologio/SKILL.md    ← το skill του εξοδολογίου για το Claude Code
└── .agents/skills/exodologio/SKILL.md    ← το ίδιο skill για το Codex
```

Κάθε φάκελος έχει ένα σύντομο README που λέει τι μπαίνει μέσα. Οι φάκελοι `.claude` και `.agents` είναι κρυφοί: στο Mac τους βλέπεις με Cmd + Shift + τελεία.

### Γιατί τα ονόματα των φακέλων είναι με λατινικούς χαρακτήρες

Οι φάκελοι λέγονται `logistirio/` και όχι `λογιστήριο/`, όπως και στα παραδείγματα των μαθημάτων. Τα ελληνικά ονόματα φακέλων δουλεύουν στον υπολογιστή σου, αλλά σπάνε εύκολα στη διαδρομή: το Mac και τα Windows γράφουν τους τόνους με διαφορετικό τρόπο και το git βλέπει «άλλο» αρχείο, τα ZIP ανοίγουν με περίεργους χαρακτήρες σε παλιά Windows, και ο agent πρέπει να γράφει διαδρομές στο terminal (τερματικό) χωρίς λάθη. Τα αρχεία μέσα στους φακέλους μπορούν να είναι στα ελληνικά, και είναι.

## Το skill του εξοδολογίου

Το παράδειγμα του μαθήματος για τα skills, έτοιμο. Βάζεις τις αποδείξεις του μήνα στο `logistirio/apodeixeis/2026-11/` και λες στον agent «κάνε το εξοδολόγιο του Νοεμβρίου». Διαβάζει κάθε απόδειξη, κρατάει ημερομηνία, προμηθευτή, ποσό και ΦΠΑ, και φτιάχνει ένα CSV για τον λογιστή σου στο `logistirio/anafores/`. Ό,τι δεν διαβάζεται καθαρά, σε ρωτάει.

Το ίδιο skill υπάρχει δύο φορές, γιατί κάθε εργαλείο το ψάχνει σε άλλο σημείο:

- **Claude Code:** `.claude/skills/exodologio/SKILL.md`
- **Codex:** `.agents/skills/exodologio/SKILL.md`

Αν αλλάξεις το ένα, αντέγραψε την αλλαγή και στο άλλο. Αν η ομάδα σου δουλεύει μόνο με το ένα εργαλείο, σβήσε τον φάκελο του άλλου.

## Πριν βάλεις αληθινά αρχεία

- **Ο φάκελος αυτός είναι δημόσιος στο GitHub. Το δικό σου αντίγραφο δεν πρέπει να είναι.** Αν τον ανεβάσεις σε δικό σου repo, κάν' το private. Το `.gitignore` κρατάει ήδη έξω από το git τις αποδείξεις και τις αναφορές, αλλά τα αρχεία του `gnosi/` και των `sales/` και `marketing/` δεν τα κρατάει.
- **Δούλεψε με επαγγελματικό πακέτο.** Τι γίνεται με τα δεδομένα σου σε κάθε πακέτο θα το βρεις στο μάθημα [Τα δεδομένα σου, ανά πακέτο](https://melias.ai/el/academy/asfaleia-dedomenon-chatgpt-claude/).
- **Στην αρχή, μην πατάς «ναι σε όλα».** Άσε τον agent να σε ρωτάει πριν από κάθε email, σβήσιμο ή αλλαγή που δεν γυρίζει πίσω.

## Τα μαθήματα που πάνε μαζί

| Θέμα | Μάθημα |
|---|---|
| Ο φάκελος του agent (repo) | [Ο φάκελος του agent: το σπίτι όπου δουλεύει](https://melias.ai/el/academy/fakelos-agent-repo/) |
| Το AGENTS.md και το CLAUDE.md | [AGENTS.md και CLAUDE.md: οι πρώτες οδηγίες του agent](https://melias.ai/el/academy/agents-md-claude-md/) |
| Ο φάκελος `gnosi/` | [Τι είναι το context και γιατί ζει στον φάκελο του agent](https://melias.ai/el/academy/ti-einai-context/) |
| Το skill του εξοδολογίου | [Τι είναι ένα skill: ο πρακτικάριος που μαθαίνεις μία φορά](https://melias.ai/el/academy/ti-einai-skill-ai-agent/) |
| Οι κανόνες στο AGENTS.md | [Επίβλεψη AI agent: σαν νέος συνάδελφος](https://melias.ai/el/academy/epivlepsi-ai-agent/) |
| Claude Code ή Codex | [Claude Code ή Codex: ποιον AI agent να διαλέξω;](https://melias.ai/el/academy/claude-code-i-codex/) |

---

## In English

**agent-starter-kit** is a ready-to-copy folder for a small company that wants to start working with an AI agent in Claude Code or Codex. It is the hands-on companion to the free [Melias Academy](https://melias.ai/academy/) lessons. The templates are in Greek, because the kit is made for Greek teams, but the structure works in any language.

**Quick start**

1. Download the ZIP (green **Code** button) or clone the repo.
2. Open the folder in Claude Code or Codex.
3. Tell the agent: «read AGENTS.md and tell me what you can do». Then fill in every `[συμπλήρωσε: …]` (fill in) placeholder together with it.

**What is inside:** `AGENTS.md` (the agent's first instructions), `CLAUDE.md` (points Claude Code to `AGENTS.md`), `gnosi/` (company context: who you are, tone of voice, customers), `logistirio/` (accounting, with a receipts folder), `sales/`, `marketing/`, and a monthly expense report skill in `.claude/skills/` (Claude Code) and `.agents/skills/` (Codex). Folder names use Latin characters on purpose: Greek folder names break in git, ZIP files and terminal paths.

**Matching lessons:**
[The AI agent's folder (repo)](https://melias.ai/academy/ai-agent-folder-repo/) ·
[AGENTS.md and CLAUDE.md](https://melias.ai/academy/agents-md-claude-md/) ·
[What is context](https://melias.ai/academy/what-is-context-ai/) ·
[What is an AI agent skill](https://melias.ai/academy/what-is-an-ai-agent-skill/) ·
[Supervising an AI agent](https://melias.ai/academy/supervising-an-ai-agent/) ·
[Claude Code vs Codex](https://melias.ai/academy/claude-code-vs-codex/)

Your own copy should be a **private** repo. Receipts and reports are already in `.gitignore`.

---

Made by Melias: https://melias.ai

Άδεια χρήσης / License: [MIT](LICENSE)
