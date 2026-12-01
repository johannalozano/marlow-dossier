# Day-one pitch

> Module 1 · Choose the Right Client and Pitch the Plan
> Marlow, commercial onboarding. Your first meeting with the sponsor.

You have chosen Marlow. Before anyone has mapped the desk, you pitch Dana Ruiz a first plan. You do not know enough yet, and that is normal: say what you know, what you would build, and what you still need to find out.

Talk it through with your group, then write your own. Each person commits their own copy with the message `Pitch Marlow to Dana.` In Module 6 you compare this pitch with your finished dossier.

Keep each part to a short paragraph, or one sketch. The whole pitch should take two minutes to present.

## 1. The problem or the use case

What is broken, and the use case you would focus on first. Cite `marlow/engagement.md`.

The desk has common issues and inefficiencies that could be avoided. Today a file takes a median of 11 days against a target of 5 days, and compliance sends each file back 2.3 times on average (`marlow/engagement.md`, `marlow/desk-sample.md`). I would start with the missing source document, because it was the most common reason: it affected 14 of 30 returned files in the sample, almost half (`marlow/desk-sample.md`).

## 2. How the work is done today

Who touches a file, and which systems hold what? One or two sentences. Cite `marlow/README.md` or `marlow/cast.md`.

Priya, the relationship manager, builds the credit file, files the documents in Vault, drafts the memo in Memo, signs it and sends it to Elena in compliance. Elena checks the Screen status and either clears the file or sends it back to Priya, and this repeats until she clears it. After the credit committee sits, Ruth writes the minute in Memo, and only then Sam books the facility in Ledger. I don't yet know where the 11 days go (`marlow/cast.md`, `marlow/README.md`).

## 3. A rough system sketch

Boxes and arrows: what the system reads, what it drafts, and where a person signs. Ask Claude Code for a Mermaid diagram and paste it below.

```mermaid
flowchart LR
    A["Documents"] --> B["System reads the documents"]
    B --> C["System drafts the file and quotes the source of each item (guardrails)"]
    C --> D(["Priya approves"])
    D -->|"Priya sends, if all clear"| E(["Elena reviews"])
```

## 4. How we will know it works

What would you measure, on how many files, before Dana funds the pilot?

We will measure two things on 15 files in a row: a median cycle time of 5 days or under, and zero returns for the four return reasons (we start with the missing source document). Elena confirms and counts the returns, and Dana will see the results in the checkpoint presentation (`marlow/engagement.md`).

## 5. What we don't know yet

At least three open questions you would chase in week one.

1. Where do the 11 days go?
2. What happens when a document is missing, or when the file is not all clear?
3. Who confirms the cycle time?

## 6. The ask

What you need from Dana, Sam and compliance in the first week.

- From Dana: Access to Harbor's files and workflow, so I can map how it moves. Also access to the systems Memo, Vault and Ledger.
- From Sam: His time to map how a file really moves, so I can find where the 11 days go.
- From Priya: Her time to map the process from the front line.
- From Elena: The issues she sees most often in the files she returns, so I know which return reasons matter most.
