---
layout: default
title: "Text-to-SQL — An LLM System that Answers Questions about Company Databases"
importance: 2
category: mle-en-page
portfolio: mle-en
permalink: /mle-en/text_to_sql/
---

{% include detail_style.liquid %}

<div class="pj" markdown="1">

<a class="pj-toplink" href="{{ '/mle-en/' | relative_url }}">← Projects</a>

<div class="pj-head">
  <div>
    <div class="pj-kicker">Industry · LLM System</div>
    <h1>Text-to-SQL — An LLM System that Answers Questions about Company Databases</h1>
    <p class="pj-lead">An end-to-end system where users ask about enterprise databases in plain language, and an LLM retrieves the relevant context, writes SQL, runs it, and answers. Semantic routing cut response time for general chat by 90%.</p>
  </div>
  <aside class="pj-side">
    <span class="pj-label">Details</span>
    <p>Jun 2024 – Aug 2024<br>FPT Software (Hanoi, Vietnam)<br>Machine Learning Engineer Intern</p>
    <span class="pj-label">Tags</span>
    <div class="pj-tags"><span>Python</span><span>LLM</span><span>LangChain</span><span>RAG</span><span>OpenSearch kNN</span><span>BERT</span><span>MSSQL</span><span>SQLite</span></div>
  </aside>
</div>

<div class="pj-figure"><img src="{{ '/assets/img/txt-to-sql.png' | relative_url }}" alt="Text-to-SQL architecture"></div>

<div class="pj-body" markdown="1">

Checking company data usually means writing SQL yourself or asking someone who can. This project turns that process into a conversation: the system understands the question, generates and executes the SQL, and returns the result as an answer.

## Not every question needs SQL

Users don't only ask about data. Sending greetings and small talk through the full pipeline makes responses needlessly slow. So a semantic router first classifies each incoming question and lets the LLM answer general chat directly. This branch reduced response time for general conversation by 90%.

## Retrieve context, constrain the output

Data questions go to the RAG pipeline. BERT-based embeddings and OpenSearch kNN search find the context needed for SQL generation and pass it to the LLM. I constrained the LLM's output to a JSON format through prompting, so the generated SQL could be parsed reliably, executed automatically on MSSQL and SQLite, and handled gracefully on errors.

## Keeping the conversation going

To understand follow-up questions that depend on earlier turns, I managed conversation context with LangChain memory, controlled token length to stay within the model's context window, and stored conversation history in SQLite.

</div>

<div class="pj-bottom"><a class="pj-toplink" href="{{ '/mle-en/' | relative_url }}">← Back to list</a></div>

</div>
