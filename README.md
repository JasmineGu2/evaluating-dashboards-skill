# evaluating-dashboards-skill

A structured skill for evaluating dashboards through a decision-first lens.

## What Is a Skill?

A skill is a reusable instruction file that guides how an AI model approaches a specific type of problem.  
Instead of relying on generic prompts, a skill encodes a repeatable thought process (principles, evaluation order, and common failure modes) so feedback is consistent and structured.

This skill defines how to review dashboards as decision tools from a product lens.

## Background

I built this after an inspiring conversation about the direction of the ADP platform, which pushed me to reflect and research on the best practices and philospohies behind dashboards. Through further research and thinking, I developed a clearer point of view: dashboards shouldn’t be treated as static reports, but as products that drive clear, repeatable decisions. (inspired by a Shopify article!)

This repo captures that thinking in a structured, reusable format.

## Goal

Ensure dashboards are built and reviewed around decisions, not just data.

## When to Use This Skill

Apply this skill when:

- Reviewing a dashboard design before conducting UAT
- Refactoring an existing dashboard    
- Stress-testing whether a dashboard truly drives action  

## What This Skill Focuses On

When reviewing a dashboard, it prioritizes:

- The decision it’s meant to drive  
- Clear and consistent metric definitions  
- Proper context (trends, targets, comparisons)  
- Segmentation to avoid misleading aggregates  
- Diagnostic depth (can we see why something changed?)  
- Clarity over clutter  

The principle is simple: evaluate structure first, polish second.

## Why I Built This

In practice, dashboard reviews often become subjective  
(“make this chart cleaner”) instead of strategic  
(“what decision does this influence?”).

This skill makes the review process more explicit and repeatable.
