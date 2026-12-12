---
id: vendor-rfq
version: 1
origin: { layer: example-company, play: vendor-rfq, version: 1 }
title: Vendor shortlist and request for quote
inputs:
  category: { type: string, required: true, description: What to buy }
  region: { type: string, required: true, description: Where the supplier must be }
  shortlist_size: { type: number, default: 10 }
  quantity: { type: string, default: "quantity to be confirmed" }
steps:
  - id: shortlist
    kind: agent_task
    title: "Shortlist {{shortlist_size}} {{category}} suppliers in {{region}}"
    skill: supplier-research
    context:
      - { resource: supplier-registry, query: search, params: { category: "{{category}}", region: "{{region}}" }, as: registry_matches }
    output:
      type: record
      record_type: supplier-shortlist
      entity: { type: supplier, key: domain, path: suppliers }
      fields: [suppliers]
    done_checks:
      - { check: count, path: suppliers, equals: "{{shortlist_size}}" }
      - { check: unique, path: suppliers, key: domain }
      - { check: required_fields, path: suppliers, fields: [name, domain, email, source_url] }
      - { check: matches_source, path: suppliers, resource: supplier-registry, query: by_domain, key: domain, fields: [name, email, category, region], sample: 1 }
    chase_after: 10m
    give_up_after: 30m
  - id: draft
    kind: agent_task
    foreach: shortlist.suppliers
    title: "Draft a request for quote to {{item.name}}"
    skill: rfq-writing
    output: { type: draft, fields: [to, subject, body] }
    done_checks:
      - { check: required_fields, fields: [to, subject, body] }
      - { check: equals, field: to, value: "{{item.email}}" }
      - { check: contains, field: body, all: ["{{category}}", "{{quantity}}"] }
    chase_after: 10m
    give_up_after: 30m
  - id: send
    kind: action
    foreach: draft
    title: "Send the request for quote to {{item.to}}"
    action: message.send
    params_from: draft
    verify: { check: sent_exactly, resource: mail, query: sent }
    chase_after: 10m
    give_up_after: 1h
outcomes:
  - id: reply_received
    after_step: send
    foreach_item: true
    within: 3d
    resource: mail
    query: replies
    params: { from: "{{item.to}}" }
    on_miss: { inbox: "No reply from {{item.to}} within the window: follow up or drop" }
---
Shortlist suppliers from the registry, draft a request for quote to each, and
send each one only after a person approves it. The verifier checks the
shortlist against the registry, each draft against its supplier, and each
sent message against exactly what was approved. A reply within the window is
the outcome.
