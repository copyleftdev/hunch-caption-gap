# Caption Gap

Run `hunch try .` with Hunch CLI alpha 4 or later. This playbook replays synthetic judgments comparing a spoken line with its onscreen text. It does not transcribe audio or inspect a video.

The policy routes material omissions, uncertain answers and confidence below 0.90 to review. A faithful paraphrase at 0.90 passes. These examples test the policy, not a model's ability to detect errors.

Based on the Apache-2.0 copyleftdev/hunch-template package layout. The question, policy and fixtures are new.