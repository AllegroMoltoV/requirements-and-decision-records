# Requirements and Decision Records

[![a11v lab](https://a11v.dev/badge.svg)](https://a11v.dev/team-habits)

Separate a requirement from a proposed implementation and record who will revisit each provisional decision.

## Install in a project

Download this repository or clone it. Copy each skill folder from [skills/](skills/) to the corresponding directory in your project. Keep the folder names intact. Check for existing folders before copying. Start a new session in the project.

| Skill | Codex | Claude Code |
| --- | --- | --- |
| [requirements-vs-means](skills/requirements-vs-means/SKILL.md) | `.agents/skills/requirements-vs-means/` | `.claude/skills/requirements-vs-means/` |

Local installation works without an Agensi account. Leave the `agensi/` directory out of your local skills directory.

## Try it

> We need to reduce abusive requests. Try a cap of 40 requests per hour until the product lead reviews the beta results. Draft the decision record.

The goal is abuse prevention. The cap is provisional. The record names the product lead, the beta review and the evidence needed to keep or change the cap.

## Access

Supply the request and any existing decision record. Ask for a draft when you only want a proposal. The person responsible for the decision confirms the requirement.

## Use through Agensi

Open [Requirements and Decision Records on Agensi](https://www.agensi.io/skills/requirements-and-decision-records). With Agensi connected, ask your agent to run `start-here` from `requirements-and-decision-records` for this project. Review the proposed changes to project instructions.

## Move from Team Habits

The original Team Habits listing has been retired. Choose the skills to move. For Agensi, request a partial migration with this pack's `start-here`. For a direct install, verify the selected local skills in a fresh session instead. After verification, remove only the corresponding unchanged calls to the retired listing. Review custom rules separately. Keep local instructions and other selections intact. Report remaining retired calls, including any independent plan review without a replacement.

## Rebuild the Agensi package

The `main` branch is the source for this pack. From the repository root, run the following code with Python 3. It reads committed bytes directly from Git so local line endings do not affect the package. The archive includes the [Agensi setup instructions](agensi/start-here.md) under their distribution path. The script prints the source commit and refuses to overwrite an existing archive.

```python
from subprocess import check_output
from zipfile import ZipFile

commit = check_output(["git", "rev-parse", "main"], text=True).strip()
files = {
    "LICENSE": "LICENSE.txt",
    "skills/requirements-vs-means/SKILL.md": "skills/requirements-vs-means/SKILL.md",
    "agensi/start-here.md": "skills/start-here/SKILL.md",
}
with ZipFile(f"decisions-{commit[:12]}.zip", "x") as archive:
    for source, target in files.items():
        data = check_output(["git", "show", f"{commit}:{source}"])
        archive.writestr(target, data)
print(commit)
```

Compare the extracted paths and SHA-256 digests with the intended release before submitting. Keep the ZIP outside version control.

## License

[MIT](LICENSE)

---

<img src="https://raw.githubusercontent.com/AllegroMoltoV/a11v-dev/main/site/assets/logo-on-light.svg#gh-light-mode-only" alt="a11v lab" width="120"><img src="https://raw.githubusercontent.com/AllegroMoltoV/a11v-dev/main/site/assets/logo-on-dark.svg#gh-dark-mode-only" alt="a11v lab" width="120">

by [a11v lab](https://a11v.dev/team-habits).

a11v lab のロゴは、このリポジトリのライセンスの対象外です。 / The a11v lab logo is not covered by this repository's license.
