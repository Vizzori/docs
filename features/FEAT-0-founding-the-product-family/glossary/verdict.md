# Verdict

plow's validator's signed statement that one patch passed every check, bound to the patch's digest
and the base commit it was checked against. A patch that fails a check gets no verdict: plow
returns a refusal that names the check and the reason, records it, and signs nothing.

The validator runs vizzori's [model-free checks](model-free-checks.md), then the model patch check.
When both pass, the verdict signer signs the verdict. The [bot-applier](bot-applier.md) pushes a
patch only when its digest matches a valid verdict, and a merge by plow uses the commit hash the
verdict names. When the base branch moved before that merge, a recheck signs a second verdict for the
same patch on the newer base; it allows the merge and is never pushed
([decision 0013](../adrs/0013-recheck-on-the-moved-base.md)).

The word has two other senses nearby. Inside a vizzori review, a verifier's verdict confirms or
refutes one candidate finding. And plow's documents call vizzori's review result "vizzori's verdict";
that one is advisory, comes from vizzori's application programming interface (API), and is never signed by plow.
