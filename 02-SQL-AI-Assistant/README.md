# SQL AI Assistant

## Overview

A natural-language-to-SQL workflow that uses database schema context and a language model to generate SELECT queries, then supports running the query against a MySQL database.

## Workflow

Chat Input / Text Input → Prompt Template → Language Model → SQL Database → Parser / Text Output

## What I learned

Explored prompt design for SQL generation, providing database schema context, connecting a database to an LLM workflow, and restricting generated queries to read-only SELECT statements.

## Requirements

Langflow, a configured language model, MySQL, and a database with a compatible schema. Update the database connection string before running.

## How to use

1. Open Langflow.
2. Import `workflow.json`.
3. Configure the required model and any external services using your own credentials.
4. Test the workflow with sample inputs.

This folder contains the exported Langflow workflow. Screenshots are optional and can be added later if available.
