# Phase A: Ethical analysis grounded in Task 6

## 1. From the Task 6 artifact to an ethical question

### Personal reflection on the artifact

What bothered me about the video was the constant smile. When the presenter explained what went wrong, particularly the losses, he still looked happy and proud. The words described a disappointing result, but the face communicated something else. That was a total mismatch to me. My evaluation logged an expression problem; reflecting on it now, the ethical issue is that the generated performance gave the message an attitude I did not intend.

This matters even when the statistics are accurate. A viewer might interpret the smile as the speaker being pleased about the losses or not taking them seriously. I therefore need to check the complete performance, including expression and tone, rather than assume that an accurate script guarantees a faithful message.

Cloning a specific person's face or voice never crossed my mind. I selected the ready-made HeyGen avatar and an automated voice instead. I did not explore a custom cloning workflow, so I cannot say what verification it would have required. Seeing an option and using that option are different kinds of evidence.

There is nothing I actually created in Task 6 that I would now refuse to repeat as a clearly disclosed experiment. My refusal concerns a use I did not undertake: using a specific person's face or voice without their approval, especially to make them say something they refuse to say. I would keep “we” and “our” in this hypothetical coach-style script. Those words fit the intended perspective; the disclosure and framing must make clear that this is an analytical simulation, not an actual coach's statement.

My personal rule is that organizational permission does not replace the represented person's specific approval. Their identity and reputation are attached to the statement. If they refuse, I would not create it even if the organization allowed it. To me, overriding that refusal feels like taking control of someone else's identity. This is an ethical boundary, not a claim that every unauthorized synthetic use is automatically a crime.

### What the record establishes

Task 6 used ElevenLabs' stock Roger voice to narrate verified sports analysis, then supplied a shortened audio track to HeyGen's stock Vernon avatar. The process log records about ten minutes for the first audio, five for the shortened version and thirty-five for the avatar workflow. The 118-word revision yielded approximately 38 seconds of speech. These are observations about that session, not current claims about either vendor's plans or safeguards. [T6-L](https://github.com/prasadpatil0103/Task_06_Deep_Fake/blob/9f399eb137d923a9b689bb32adbfaa5b2a0f904d/logs/PROCESS_LOG.md)

The script's figures came from Task 5. However, verified numbers do not verify the implied speaker. A coach-like delivery using “we” or “our” can imply participation or institutional authority if viewers miss the hypothetical framing. I would retain those words in the simulated coach perspective, while making that distinction explicit. A stock avatar avoids impersonating a named coach, but context can still encourage false attribution. The central ethical question is therefore broader than whether the statistics are accurate: who appears to be taking responsibility for the recommendation? [T6-S](https://github.com/prasadpatil0103/Task_06_Deep_Fake/blob/9f399eb137d923a9b689bb32adbfaa5b2a0f904d/script/SCRIPT.md)

The evaluation records natural handling of numbers and simulated breathing, but weak rhetorical emphasis. In video, the avatar maintained a broad smile through discussion of losses and through a closing directive. That mismatch matters ethically because generated facial expression can add an attitude the scriptwriter never intended. A factually correct sentence can become dismissive or insensitive through performance. [T6-E](https://github.com/prasadpatil0103/Task_06_Deep_Fake/blob/9f399eb137d923a9b689bb32adbfaa5b2a0f904d/EVALUATION.md)

These observations suggest why the final rendered performance needs review, rather than approval of the script alone. They do not prove a permanent architectural limitation of avatar systems. Nor do sparse frame samples establish an abnormal blink rate: a blink could occur between samples. Task 7 retains the documented expression mismatch while narrowing Task 6's broader claims. My reflection above adds how the expression mismatch affected my interpretation, while these technical observations remain grounded in the recorded evaluation. [T6-E](https://github.com/prasadpatil0103/Task_06_Deep_Fake/blob/9f399eb137d923a9b689bb32adbfaa5b2a0f904d/EVALUATION.md)

### Safeguards observed and safeguards not tested

The log reports a duration cap, download restrictions and a visible tiled watermark. These constraints affected workflow, but a business restriction is not evidence of consent protection. HeyGen's onboarding presented a cloning option and no verification was encountered in the stock-avatar workflow. Because cloning was not completed, the observation does not establish that a cloning workflow had no later verification. ElevenLabs cloning was unavailable on the tier used, so its consent process was also not tested. [T6-L](https://github.com/prasadpatil0103/Task_06_Deep_Fake/blob/9f399eb137d923a9b689bb32adbfaa5b2a0f904d/logs/PROCESS_LOG.md)

The experiment used stock assets. That choice reduced direct identity impersonation, but catalog access does not itself establish the actor's permissions for every possible message. A responsible office must verify the intended license and avoid implying that the actor personally endorses the script. The proposed policy distinguishes a licensed generic performance from custom replication of an identifiable athlete or coach.

### Detection and provenance: bounded evidence

The documented Hive result for one extracted frame was 2.9% AI-generated and 0% deepfake, with an overall negative verdict. Video submissions returned a demo error; Deepware was unavailable; the audio detector test was not run. Consequently, the study supports neither a video-detection accuracy estimate nor a claim that all detectors fail. An image detector may also be evaluating a different target from re-animation of a photographic avatar. The defensible finding is that this negative still-frame result did not establish the authenticity of the speech or performance. [T6-D](https://github.com/prasadpatil0103/Task_06_Deep_Fake/blob/9f399eb137d923a9b689bb32adbfaa5b2a0f904d/detection/DETECTION.md)

The screen recording retained visible HeyGen marks but lacked an observed generation credential in the inspected metadata and raw string scan. This does not prove an original downloadable file had no credential, because that original was not obtained. A raw string scan is not full cryptographic validation. The reported “Anthropic Files” credential on a processed frame identified a later operation, without establishing the earlier generation history. It was incomplete provenance, not necessarily a false statement. C2PA can carry ingredient histories; describing the standard generally as “last-writer-wins” overstates this experiment. [T6-D](https://github.com/prasadpatil0103/Task_06_Deep_Fake/blob/9f399eb137d923a9b689bb32adbfaa5b2a0f904d/detection/DETECTION.md); [C2PA](https://spec.c2pa.org/specifications/specifications/2.4/explainer/Explainer.html)

## 2. Reasoning across four axes

Each scenario below is invented and uses the same basic capability as Task 6.

### Truth: an accurate-looking fabricated recap

An athletics staff member generates a stock-avatar recap claiming the team improved its scoring average by 20%. They have selected an unsupported number because a sponsor wants an upbeat post. The video is clearly labeled synthetic, but it is published on the official account and uses the office's visual template. A student journalist repeats the improvement figure in a season summary, and a recruit's family treats it as evidence that the program is progressing.

Disclosure answers how the speaker was generated; it does not answer whether the claim is supported. Official publication lends credibility to the number even without a real person's face. The ethical failure is a fabricated factual assertion reinforced by institutional distribution. The policy therefore requires a factual reviewer and source records, and prohibits fabricated statistics regardless of labeling. Correction must reach the original channels and known recipients, not merely replace the source file.

### Consent: an approved voice used for an unapproved position

An adult athlete authorizes a synthetic version of their voice for one restricted internal accessibility explainer. Later, a producer reuses the voice in a fundraising appeal saying that the athlete personally supports a donor campaign. The appeal uses accurate campaign information and includes an AI label. The athlete objects because they never agreed to endorse the campaign, but worries that challenging the office could damage relationships with staff.

The ethical boundary is not crossed only when a model is created without permission. Reuse can exceed the purpose, audience or message that was approved. General consent to recording or university promotion cannot substitute for approval of this statement. The power imbalance also makes a signature insufficient evidence of free choice. The proposed policy prohibits identity cloning for external communications, permits only a narrow internal accessibility pilot and requires independent consent collection with no participation consequences. Even an apparently valid general release does not establish permission for this fabricated endorsement. The private pilot would itself need a specific accessibility justification; this hypothetical is not permission to conduct an experiment with a real athlete for Task 7.

### Context: the same clip becomes a coach's announcement

A labeled stock-avatar analysis explains why offense deserves attention and names a player. A fan account crops the video into a vertical excerpt, replaces the caption with “Coach reveals next season's plan” and circulates it in a recruiting discussion. The excerpt's viewers do not see the repository disclosure or the introductory slide. The clip's statistical content remains unchanged, but it now appears to announce an actual staffing or strategy decision.

Meaning changed through attribution and placement rather than through editing the words. A label only in the description cannot travel reliably with an excerpt. Persistent on-screen disclosure, a spoken introduction, an office verification page and prepared shareable cuts make accidental misattribution harder. They cannot stop a determined editor. The office must also refuse framing that creates avoidable confusion, including a generic presenter speaking as the team's actual coach.

### Scale: individualized messages create individualized accountability gaps

The office produces 500 stock-voice donor updates from a template. The approved template describes a team's season accurately, but a spreadsheet mapping error assigns one athlete's name to another team's record. Several messages reach families before anyone sees the error. A producer argues that the template was already approved and manual review of every output would defeat the purpose of automation.

Scale changes both exposure and the practicality of review. Approval of the template does not validate the joins, recipient mapping or generated outputs. The office has created hundreds of apparent statements without capacity to inspect or recall them. The policy therefore prohibits unattended public batch publication and requires individual final-output review. That sacrifices volume deliberately: if the office cannot review the outputs, it has not earned the ability to publish them at scale.

## 3. Mitigations: promises and failure boundaries

The survey is limited to mechanisms needed to evaluate the proposed policy. It does not analyze real victims or documented harmful incidents.

| Mitigation | What it offers | Where it breaks | Consequence for this policy |
| --- | --- | --- | --- |
| Visible and spoken disclosure | Gives viewers a direct explanation of synthetic narration and presentation | Cropping, audio separation, inaccessible text and misleading captions can sever it from content | Require persistent visual labels, spoken disclosure and independently labeled excerpts |
| Provenance and credentials | Makes signed production assertions tamper evident and can preserve ingredient histories | Participation and trust are incomplete; capture can lose metadata; a valid signature does not prove truth or consent | Preserve credentials where supported, keep a separate production record and verification page, never treat a credential as factual approval |
| Detection and forensic review | Can flag suspicious material and guide further investigation | False results, unsupported media types, transformations and unavailable tools limit confidence | No detector score clears publication; compare with controlled originals and verified human contacts |
| Law and regulation | Creates enforceable prohibitions, remedies and some platform duties | Scope, jurisdiction, exceptions, enforcement delays and changing rules leave gaps | Counsel checks applicable obligations; office restrictions remain stricter than legal minimums |
| Platform rules | Provides disclosure controls and reporting/removal routes | Rules do not ensure every upload is labeled or every redistribution retains the context | Use native disclosure controls in addition to embedded labels; document reports and follow up |
| Professional norms | Establishes expectations that people remain responsible for verification and representation | Norms vary by field, may be voluntary and weaken under workload or incentives | Assign named reviewers, protected refusal routes and records that can be audited |

### Disclosure, provenance and detection in relation to Task 6

The visible marks survived the documented screen-capture workflow because they were part of the image. That observation favors disclosure embedded in the media, but a vendor logo is not as clear as a statement that the speech and presenter are synthetic. Audio-only material needs audible disclosure; silent viewers need visual disclosure. Neither substitutes for accessible captions and transcripts. [T6-D](https://github.com/prasadpatil0103/Task_06_Deep_Fake/blob/9f399eb137d923a9b689bb32adbfaa5b2a0f904d/detection/DETECTION.md)

C2PA verifies aspects of signed provenance and integrity, not whether an event happened as claimed. Its support for ingredient histories and recovery mechanisms is useful, but cannot restore a history that was never captured or reliably associated with the file. NIST's technical overview treats detection, watermarking and provenance as complementary approaches with different limitations. The Task 6 session is a concrete illustration of why the office should layer them rather than depend on one. [C2PA](https://spec.c2pa.org/specifications/specifications/2.4/explainer/Explainer.html); [NIST](https://doi.org/10.6028/NIST.AI.100-4)

### Legal and regulatory terrain

Different legal mechanisms address different harms. The FTC's government and business impersonation rule concerns materially deceptive impersonation in its scope; it is not a universal permission system for synthetic speech. Election-related approaches include disclosure requirements and restrictions around deceptive media, with different definitions and legal challenges. The TAKE IT DOWN Act addresses specified nonconsensual intimate depictions, including digital forgeries, and imposes notice-and-removal duties on covered platforms. These categories demonstrate that regulation targets particular harms and actors, not one complete synthetic-media problem. [FTC](https://www.ftc.gov/legal-library/browse/rules/impersonation-government-businesses-rule); [ELECTIONS](https://www.ncsl.org/elections-and-campaigns/artificial-intelligence-ai-in-elections-and-campaigns); [TIDA](https://www.govinfo.gov/content/pkg/PLAW-119publ12/html/PLAW-119publ12.htm)

This policy makes no determination that a specific university or post falls within any particular statute. A legal check must consider the actual institution, publication, jurisdiction and current law. A lawful promotional message may still exploit an athlete's identity or imply an approval that never occurred. Legal permission therefore cannot replace institutional judgment.

### Platform policy and professional practice

YouTube requires disclosure of realistic generated or altered content in specified circumstances and supplies an upload control. That is a published platform commitment, not evidence that enforcement reliably catches every violation. An office can control its own upload selections but cannot presume that a fan's copy or an extracted audio clip will preserve the same interface label. [YT](https://support.google.com/youtube/answer/14328491)

The following are specific institutional positions, not universal rules for their sectors. Each contributes a different boundary, and each depends on enforcement by people or organizations.

| Field and primary source | Published position | Limit and relevance to athletics |
| --- | --- | --- |
| Journalism: Associated Press | AP retains human review and verification and prohibits generative creation or alteration of news photography. [AP](https://www.ap.org/the-definitive-source/announcements/ap-updates-newsroom-standards-for-artificial-intelligence/) | A newsroom's documentary standard does not automatically govern all promotional illustration. It does support separating authentic game evidence from generated explainers. |
| Entertainment: SAG-AFTRA | Its published background-actor guidance requires clear consent describing use and medium, with renewed consent for different projects or uses under the relevant contracts. [SAG](https://www.sagaftra.org/ai-background-questions) | These are contract-specific protections, not universal rights guaranteed by a stock-tool account. They support documenting intended use and refusing blanket identity permissions. |
| Advertising: FTC | Staff guidance distinguishes AI avatars from fake testimonials: there is no blanket avatar ban under the reviewed rule, but a portrayed endorsement can still be deceptive. [ADS](https://www.ftc.gov/business-guidance/resources/consumer-reviews-testimonials-rule-questions-answers) | This is regulatory guidance rather than a voluntary professional code. An athlete-like speaker must not imply actual personal experience or endorsement merely because the script is promotional. |
| Education: UNESCO | Its education/research guidance emphasizes human agency, privacy and institutional evaluation of tools. [EDU](https://www.unesco.org/en/articles/guidance-generative-ai-education-and-research) | The guidance is not an athletics-specific binding rule; implementation and resources remain institutional responsibilities. It supports independent consent and data minimization where students face authority relationships. |
| Political consulting: AAPC | Its generative-AI statement rejects deceptive deepfake content, including attempts to cure it with a disclaimer. Its disclosure framework distinguishes persuasion from fabricated evidence. [AAPC](https://theaapc.org/advocacy/policy-statement-on-generative-ai/); [AAPC-D](https://theaapc.org/meaningful-disclosure-framework/) | Association rules do not bind every consultant or guarantee enforcement. The framework permits some authorized synthetic production with less disclosure than this athletics policy, showing that professional standards differ. |

These sources justify neither a universal AI ban nor permission for every labeled use. Athletics communications combines promotion with statements audiences treat as official information. I propose stricter disclosure for synthetic speakers even where a platform or another profession might allow an exception. The relevant benefit is easy-to-access narration of verified institutional information; manufacturing an individual's personal participation is a different act.

### Does this experiment show that detection is falling behind?

The recorded generation workflows produced usable outputs, while the attempted detector workflow yielded one still-frame negative result and no usable video result. That establishes a practical imbalance in this session. It does not establish the direction of industry-wide progress: there was no representative benchmark, longitudinal comparison or successful audio-detector test. The policy follows the narrower conclusion that the office cannot delegate publication responsibility to the tested workflow. [T6-L](https://github.com/prasadpatil0103/Task_06_Deep_Fake/blob/9f399eb137d923a9b689bb32adbfaa5b2a0f904d/logs/PROCESS_LOG.md); [T6-D](https://github.com/prasadpatil0103/Task_06_Deep_Fake/blob/9f399eb137d923a9b689bb32adbfaa5b2a0f904d/detection/DETECTION.md); [NIST](https://doi.org/10.6028/NIST.AI.100-4)


## 4. Accountability and the move to policy

The normative position advanced here places primary responsibility on the producing office and the person authorizing publication. They control the script, assets, review and initial distribution, and know what was synthesized. Vendors and distribution platforms have distinct responsibilities for the capabilities and channels they provide; regulators set enforceable boundaries. Audiences can question a clip, but should not bear the main burden of reconstructing its origin.

My own review would be the first check: I should verify the facts, script and finished performance. The organization should independently review the work and authorize publication. If a specific person's identity is represented in an otherwise permitted use, that person should approve both the words and final portrayal, because viewers will associate them with what is said. Their approval does not excuse inaccurate facts, and organizational approval cannot override their refusal. For a licensed stock asset, the office must instead establish the provider's permissions for that generic use and avoid implying a real personal endorsement.

I have not seen an athletics communications workflow firsthand. I chose this context because my Task 6 script used a coach-like perspective, not because I worked in that office. The director, contributor and reviewer roles are explicitly proposed assumptions. The policy would need local adaptation before adoption, without weakening the distinction between factual review and identity permission.

The transition from analysis to governance has four practical consequences: factual approval and identity permission are separate; a final performance needs review even after a script is approved; detector results never authorize release; and production must stop when review capacity, consent or disclosure cannot be maintained. The [Phase B policy](ATHLETICS_SYNTHETIC_MEDIA_POLICY.md) operationalizes these judgments for one assumed office rather than treating them as portable rules for every context.

## 5. Why these operational choices follow from the analysis

The policy's proposed timing rules are design decisions, not laws or measured optima. A maximum 30-day pilot consent period limits scope creep, while per-script and per-render permission protects the specific meaning of the performance. A one-year review-record baseline covers one athletics cycle, but requires the institution's records officer to approve it. A four-hour initial incident acknowledgment limits silence during circulation; it is feasible only with assigned on-call coverage. Ordinary information formats remain available when staffing cannot meet those conditions.

The internal identity pilot is deliberately narrow: it requires an access need a generic narrator or authentic recording cannot reasonably meet. That is a contested choice. A blanket ban would reduce collection and leakage risks further; allowing even a pilot acknowledges that an individual may have a legitimate reason to use their own approved identity. I cannot establish from Task 6 that such a benefit will outweigh those risks. The policy therefore assigns no right to proceed merely because a tool exists or a volunteer signs.

Layered safeguards still matter against deliberate evasion because they reduce routine mistakes, create records for correction and place barriers around institutional resources. Their purpose is not to defeat every adversary. A bad-faith actor with a personal account can bypass this office's workflow, which is why the limitations distinguish accountable internal conduct from control of the wider media environment.
