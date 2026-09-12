# CLI-spikker — Discussions ja repod (gh)

Kõik käib terminalist, ei klikkimist. Muutujad on juba õiged (`hkhk-automation/devops`).

---

## 0. Eeldused (üks kord)

```bash
gh auth status                                 # kas sisse logitud
gh auth refresh -s project,write:discussion    # kui scope puudu
```

---

## 1. Vaata olemasolevaid postitusi (numbrid + pealkirjad)

```bash
gh api graphql -F o=hkhk-automation -F n=devops -f query='
query($o:String!,$n:String!){
  repository(owner:$o,name:$n){ discussions(first:30){ nodes{ number title } } }
}' --jq '.data.repository.discussions.nodes[] | "\(.number)  \(.title)"'
```

## 2. Vaata kategooriad (id + nimi)

```bash
gh api graphql -F o=hkhk-automation -F n=devops -f query='
query($o:String!,$n:String!){
  repository(owner:$o,name:$n){ discussionCategories(first:25){ nodes{ id name } } }
}' --jq '.data.repository.discussionCategories.nodes[] | "\(.name)  \(.id)"'
```

---

## 3. Postita kokkuvõte failist (Teated alla)

Kirjuta sisu faili (nt `n2-kokkuvote.md`), siis:

```bash
REPOID=$(gh repo view hkhk-automation/devops --json id --jq .id)
CID=$(gh api graphql -F o=hkhk-automation -F n=devops -f query='
query($o:String!,$n:String!){repository(owner:$o,name:$n){discussionCategories(first:25){nodes{id name}}}}' \
  --jq '.data.repository.discussionCategories.nodes[] | select(.name=="Teated" or .name=="Announcements") | .id' | head -1)

gh api graphql -F rid="$REPOID" -F cid="$CID" -F body="$(cat ~/REPOS/teaching/n2-kokkuvote.md)" -f query='
mutation($rid:ID!,$cid:ID!,$body:String!){
  createDiscussion(input:{repositoryId:$rid,categoryId:$cid,title:"N2 · Git",body:$body}){discussion{url}}
}' --jq '.data.createDiscussion.discussion.url'
```

> Pealkiri kohe õige: `N2 · Git`, `N3 · Ansible` jne. Muuda ka failinime.

---

## 4. Nimeta postitus ümber

```bash
NUM=4                                   # postituse number (vt samm 1)
DID=$(gh api graphql -F o=hkhk-automation -F n=devops -F num=$NUM -f query='
query($o:String!,$n:String!,$num:Int!){repository(owner:$o,name:$n){discussion(number:$num){id}}}' \
  --jq '.data.repository.discussion.id')
gh api graphql -F id="$DID" -F t="N1 · SSH ja keskkond" -f query='
mutation($id:ID!,$t:String!){updateDiscussion(input:{discussionId:$id,title:$t}){discussion{title}}}' \
  --jq '.data.updateDiscussion.discussion.title'
```

## 5. Kustuta postitus (nt duplikaat)

```bash
NUM=2
DID=$(gh api graphql -F o=hkhk-automation -F n=devops -F num=$NUM -f query='
query($o:String!,$n:String!,$num:Int!){repository(owner:$o,name:$n){discussion(number:$num){id}}}' \
  --jq '.data.repository.discussion.id')
gh api graphql -F id="$DID" -f query='mutation($id:ID!){deleteDiscussion(input:{id:$id}){clientMutationId}}' >/dev/null \
  && echo "kustutatud #$NUM"
```

---

## Repod ja workflow

```bash
# starter'i muudatused GitHubi (nt uus workflow / checklist):
cd ~/REPOS/teaching/lab01-starter
git add -A && git commit -m "uuendus" && git push

# kursuse materjal (loeng/lab/materjalid) GitHubi:
cd ~/REPOS/teaching/devops
git add -A && git commit -m "N2 materjal" && git push
```

## Projects tahvel

```bash
gh project list --owner hkhk-automation
gh project create --owner hkhk-automation --title "IT-24 automatiseerimine"
```

---

## Nipid (vead, mida tegin)

- `--jq` võtab AINULT jq-avaldise (mitte `-c`). Vale `--jq -c '...'` → "accepts 1 arg(s), received 2".
- GraphQL query päises PEAB olema muutujate deklaratsioon: `query($o:String!,$n:String!){ ... }`. Muidu "Variable $o not declared".
- Pika väljundi puhul: `q` = pagerist välja.
- Body reavahetuste/jutumärkidega → alati `-F body="$(cat fail.md)"`, mitte inline query sees.
- Kategooriaid ümber nimetada saab AINULT veebis (API ei toeta `updateDiscussionCategory`).
