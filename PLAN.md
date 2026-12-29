# Market what if

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
A learned market that reacts to your own orders.

## Has anyone done it?
Taken. Yes: Simudyne sells a simulated market that reacts to your orders, its learned order-book model can already be run with one trading algorithm inserted, and Microsoft's free MarS is a learned market that takes your own orders.

## What is still missing
Independent proof that any learned market reacts to an order the way the real one would, including the price settling back afterwards. Simudyne does not state how its learned model responds to an inserted order. De1 was not reopened. No JEPA-style version was found, and nothing suggests buyers care about that.

## The simplest thing people would do instead
Replay past data with a price-impact formula, add small live trials and hard loss limits, or use a simulator with a simple feedback rule fitted to data, as in arXiv 2603.24137.

## How it could be tested
Small simulated test on the MacBook. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
