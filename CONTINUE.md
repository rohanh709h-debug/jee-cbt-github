# Project memory: JEE practice CBT (owner is a teacher)

## Continuation prompt: convert one raw paper (new chat)
Attach ONE pack, for example TAPS25-P3-1JA.zip, and paste:

> Unzip the attached pack, read RULES.md and PROMPT.txt and follow them exactly. Convert the whole paper into a typed CBT paper for the section "TAPS PAPERS 2025-2026". Solve every question yourself before looking at the key, take diagrams from the PDF with pdfimages, preview at 1280 and 390 px, and give me the JSON, check file, index entry, draft, list of changes and what I should check.

Order: TAPS25-P3-1JA, TAPS25-P3-2JA, TAPS25-P4-JA, TAPS25-P4-JM, TAPS25-P5-1JA, TAPS25-P5-2JA, TAPS25-P6-JA, TAPS25-P6-JM, TAPS25-P7-1JA, TAPS25-P7-2JA, TAPS25-P8-JA, TAPS25-P8-JM, TAPS25-P9-1JA, TAPS25-P9-2JA, TAPS25-P10-JA, TAPS25-P10-JM.
Read the "teacher should check" list of a paper before starting the next one.

## Continuation prompt: add finished papers to the site (new chat)
Attach the latest site zip and, for each finished paper, ID.json, ID.index-entry.json, ID-check.md and ID.pdf, then paste:

> Add these finished papers to my CBT site. Read CONTINUE.md first. Copy each ID.json into papers/ and each PDF into TAPS/2025-26/. Append each index entry to papers/index.json without changing or reordering existing entries, and overwrite no file. Copy the changes and "teacher should check" notes into CONTINUE.md and tick the paper in CHECKLIST.md. Open each new paper with the login stubbed, answer with its key and confirm full marks. The PDFs contain keys and solutions: if the site is public, ask me before including them. Give me the updated site zip.

## Marking schemes (set on every question as "marks": [correct, wrong])
| Exam and section | Correct / wrong |
|--|--|
| Main: single correct and numerical | +4 / -1 |
| Advanced: single correct (including match lists) | +3 / -1 |
| Advanced: multiple correct | +4 / -2, +1 per correct option if none is wrong |
| Advanced: paragraph numerical | +2 / 0 |
| Advanced: 8-question numerical section | +3 / 0 |
| Advanced: other integer sections | +4 / 0 |

Done for all existing papers except NU-P1-JA, which keeps its own stored marks (multiple +4/-1, numerical +3/0); ask the teacher before changing it.
NU-P5 to NU-P37 have no source PDF here; their numericals are taken as ordinary integer sections (+4/0).
JEE Main: only the first 5 numericals answered per subject count.

## Second-check prompt for the 2026-27 papers (optional)
Continue my JEE CBT site from the attached jee-cbt-github.zip (the raw test PDFs are inside it, in TAPS/). Read CONTINUE.md first. All 21 papers are typed. Complete at least 1 full paper in this session: solve all of P11-JA (54 questions) again from scratch as an independent check, before looking at the stored keys and notes, then compare. Preview it in a browser. Take every diagram from the paper PDF with pdfimages; do not redraw any. You have my full permission to correct questions, options and answer keys without asking; list every change in CONTINUE.md and tell me what to check. Update CHECKLIST.md (note which papers have had a second check), then give me the updated zip (keep TAPS/ inside) and the next continuation prompt, keeping the one-paper rule in CONTINUE.md.

- Update CHECKLIST.md after every batch.

## What the teacher wants
- RULE FOR EVERY SESSION (from the teacher): finish at least 1 full paper per session, then write the next continuation prompt and keep this rule in this file.
- Every paper as typed text and equations (KaTeX), with a JEE Advanced style screen.
- You may make any changes to questions, options and answer keys without asking; record each one here. You may use the internet to verify.
- Deliver one zip ready for GitHub Pages. No scripts or loose files. Keep the raw test PDFs in TAPS/JA and TAPS/JM inside it.

## Format
- papers/index.json lists 29 papers (21 from 2026-27 and 8 NU papers).
- A typed question has "html" and no "img"; an untyped one still has "img" (base64 PNG).
- Edit papers/*.json directly. Never rebuild from PDFs over typed questions.

## Progress
- P1-JA COMPLETE: all 54 typed, solved against key and previewed. All 54 keys agree.
- P2-1JA COMPLETE: all 54 typed, solved and previewed.
- P2-2JA COMPLETE: all 54 typed, solved and previewed. 52 keys kept, 2 changed (Q36, Q37).
- P3-1JA COMPLETE: all 48 typed, solved and previewed. 47 keys kept, 1 changed (Q33).
- P3-2JA COMPLETE: all 48 typed, solved and previewed. All keys agree (some ranges widened, see below).
- P4-JA COMPLETE: all 57 typed, solved and previewed. 56 keys kept, 1 changed (Q49).
- P4-JM COMPLETE: all 75 typed, solved and previewed. 1 key changed (Q43).
- P5-1JA COMPLETE: all 48 typed, solved and previewed. All 48 keys kept; a few questions changed to fit them (see below).
- P5-2JA COMPLETE: all 54 typed, solved and previewed. 52 keys kept; Q34 changed, Q49 widened.
- P6-JA COMPLETE: all 54 typed, solved and previewed. All 54 keys kept; some questions and options changed to fit them (see below).
- P6-JM COMPLETE: all 75 typed, solved and previewed. All 75 key letters and numbers kept; some questions and options changed to fit them (see below).
- P7-1JA COMPLETE: all 48 typed, solved and previewed. 47 keys kept, 1 changed (Q38).
- P7-2JA COMPLETE: all 48 typed, solved and previewed. All 48 keys kept; some questions and options changed to fit them (see below).
- P8-1JA COMPLETE: all 51 typed, solved against key and previewed. All 51 keys agree; a few questions changed (see below).
- P8-2JA COMPLETE: all 51 typed, solved against key and previewed. All 51 keys agree; several questions changed (see below).
- P9-JA COMPLETE: all 54 typed, solved against key and previewed. All 54 keys kept; some questions and options changed to fit them (see below).
- P9-JM COMPLETE: all 75 typed, solved against key and previewed. All 75 key letters and numbers kept; some questions and options changed to fit them (see below).
- P10-1JA COMPLETE: all 54 typed, solved against key and previewed. All 54 stored keys kept; some questions and options changed to fit them (see below).
- P10-2JA COMPLETE: all 54 typed, solved against key and previewed. All 54 keys kept; some questions and options changed to fit them (see below).
- P11-JM COMPLETE: all 75 typed, solved against key and previewed. 74 keys kept, 1 changed (Q73); some questions changed (see below).
- P11-JA COMPLETE: all 54 typed, solved against key and previewed (separate session, merged in). All 54 keys kept; some questions changed to fit them (see below).
- All 21 papers are typed. Next: independent second checks, one full paper per session, starting with P11-JA.

## How to type and preview
- The old page images can drop paragraph text, equations and figures (P6-JA lost three of these). Read each PDF page, not only the question image.
- In the P10 PDFs the equations are images, so pdftotext loses them: read rendered pages (pdftoppm).
- Each question: <p>stem</p><p>(A)&emsp;...</p> and so on. Math only between single $ signs; use \lt and \gt. Never redraw figures: extract the originals from TAPS/JA or TAPS/JM PDFs with `pdfimages -png`, apply the smask as transparency on white, and embed as <img src="data:image/png;base64,..."> with a px width and max-width:100%. Delete the question's "img" field.
- If a build script splits text into paragraphs, protect <img> tags first: base64 data contains "//". In the preview, check that every image has naturalWidth > 0 after decoding.
- Preview: serve the folder, run Playwright Chromium, and route the cdnjs KaTeX requests to the local npm katex/dist. Check every question at 1280 and 390 px wide, then answer all with the key and confirm full marks.
- Also look at the screenshots. Check match tables at 390 px: a table can be cut off inside its own scroll box without the page overflowing. If so, stack List-I above List-II (see P5-1JA Q28).

## Changes made (teacher has approved changes without asking)
### P1-JA
- Q36: key 2 to 1 (Lothar Meyer curve, changed in an earlier session). Stray letter in the text removed.
- Q13: added "(Take sin 53° = 4/5)" so the key 4.00 is exact (calculator value is 3.99).
- Q14: added "in newtons".
- Q25: "is incorrect" to "is/are INCORRECT" (two options are keyed).
- Q34: says Co belongs to group Y and Z is the spin of the ion.
- Q35: a symbol that showed as an empty box is typed as Tl.
- Q38, Q40: original figures from the PDF.
- Grammar or wording only: Q2, Q11, Q19, Q21, Q28, Q29, Q32, Q44, Q47, Q48, Q49, Q52, Q54.
- No options changed in value.
### P2-1JA
- Q8: option (D) Qmax to Qmin; key now A,B,C,D.
- Q16: 4 liked A and B changed to 14, fits key 6.
- Q28: reworded to the 45-degree drops so that key A,B,C is exact.
- Q31: added g = 10. Q34: theta measured from horizontal.
- Q52: "trigonal pyramidal"; IOF4 given a negative charge.

### P2-2JA
Keys
- Q36: key 2 to 1.50. With sin 37 = 3/5 the length is exactly 1.5 m. Removed "longest" and "round off", added the sin 37 value.
- Q37: key B,D to D. In (B) the cations NO2+ and NO+ are both sp and linear.
Questions and options
- Q31: now projected from the top of a 200 m tower, with g = 9.8. From the ground it lands at 4 s, before the keyed 8 s. Key 8 unchanged.
- Q1(B): added the missing + sign.
- Q23(B): 0.168 to 0.172 (exact value 3 - 2 root 2). "g exactly 10" is now g = 10.
- Q30: stone is thrown at the instant the goose is overhead.
- Q35: reworded; says the velocity is at 60 degrees at the contacts; added g = 10.
- Q38(A): now "no 3d element has a smaller radius than Ni" (Co and Ni tie in NCERT values).
- Q44: says Slater's rules and that xy is a two-digit number.
Grammar or wording only: Q5 (is/are INCORRECT), Q12, Q15, Q16, Q17, Q19, Q20 (figure marked not to scale), Q21, Q22, Q24 (axis "t,c" to "t, s"), Q26, Q29, Q33, Q34 (OMR line removed), Q37, Q39, Q42, Q43, Q45, Q46, Q47, Q49, Q50, Q52, Q53 ("which" to "how many"), Q54.
- Original figures from the PDF: Q3, Q20, Q21, Q24 (the one edit: axis "t,c" to "t,s"), Q30, Q35, Q36.

### P3-1JA
Keys
- Q33: key B (II only) to D (II and III only). N-N is longer in N2F4 (1.49 A) than in N2H4 (1.45 A).
Questions and options
- Q33(II): replaced. It compared C-H in CF3H and Cl3C-H, where the textbook order (Bent's rule) and measured values can disagree. It now reads C-F: CF3-F < CH3-F (still a true statement).
- Q6: now asks for the "exact ranges". Before, B, C and D were also true statements.
- Q22(D): "F should be at least 50 N" to "F need only be 50 N" (the old wording could be read as true).
- Q24(D): was a copy of (A); now P5 Q1 R3 S2. Added "All contacts are smooth".
- Q25: added g = 10 and "from rest".
- Q40(D): S 5 to S 3 (XeF5+ and ICl2+ do not have the same central atom). Key D kept.
- Q41(B): Q is now 2,3,5 and R is 2,3,4 (2 was missing from both). Key B kept.
- Q28: says the chain leaves the table horizontally; added sin 37 = 3/5.
- Q31: added g = 10, removed "round off".
Grammar, wording or missing data only: Q3, Q10 (List-I shows only the equations), Q11, Q13 ("= 0"), Q17 ("relative to the water"), Q18 (length l), Q19, Q21, Q23 (mass m), Q26, Q27 (units), Q29 (thrown from ground level), Q38(B) ("s" to sulphur), Q46 ("polystyrene" to "brominated polymer"), Q48 ("unbalanced").
- Original figures from the PDF: Q17, Q18, Q19, Q22, Q23, Q24, Q25 (four), Q26, Q27, Q28, Q37. Tables typed as HTML.
- P2-1JA Q2 option graphs are now the originals too.

## Teacher should check (P3-1JA)
- Q33: agree with key D and the new statement (II)?
- Q25: key B kept, so R gives 1/2. With 200 N, B runs out from under A, and A falls freely (aA = 10, aB = 20). A student using the wedge constraint gets 3/4 and picks C. Make sure this trap is intended.
- Q6: happy with "exact ranges"?
- Q20: "crossing per unit volume" and "per unit area" are unusual (the standard diffusion question has them the other way round). Kept, because key C follows from the wording as printed.
- Q44: key 4 pairs are ClO3-/SO3 2-, CH4/NH4+, H3O+/NH3, ClO4-/PO4 3-.

### P3-2JA
Keys (number format only, same answers)
- Q26: 2.66 to 2.66~2.67 (exact value 8/3).
- Q27: 2.96 to 2.96~2.97 (value 2.966).
- Q46: 23.80 to 23.80~23.82 (value 23.81).
Questions
- Q9: the old page image had lost the continued fractions; retyped from the PDF. Key 1 is correct.
- Q27: fragment speed 30 m/s to 20 m/s. With 30 the answer is 5.37 s; with 20 it is 2.97 s, which matches the key.
- Q33: by-product in the arrow "-H2O" to "-H2O2".
- Q34: (A) says "in both acids, sigma bonds are not equal in number to pi bonds"; (B), (D) "lone pair electrons" to "lone pairs". Key D kept.
- Q41: "among their own molecules or ions" added (CH2F2 can H-bond with water).
- Q45: "Number of orbital which are only basic" to "oxides".
- Grammar or wording only: Q6, Q7, Q8(D), Q11, Q22, Q26, Q37, Q40, Q46, Q47.
- Q23: REPLACED options, key A,D kept. The printed key (mu = 1) ignored the effect of tension on the normal force. Now: (A) tension zero at A and B, (B) mu = 1, (C) maximum tension at A, (D) (1 - mu^2) e^(mu pi/2) = 2 mu (mu about 0.73). Stem says the ends are free and friction is limiting everywhere.
- Q25: asks for two decimal places.
- Original figures from the PDF: Q17, 18, 19, 21, 23, 24, 25, 29, 31, 32, 39.

## Teacher should check (P3-2JA)
- Q23: agree with the new options?
- Q19: key C is right; (A) and (B) are false because the tension is (M+m)g/6.
- Q27: agree with 20 m/s?
- Q38: (C) is keyed true using NCERT dipole moments (HF 1.78 D, H2O 1.85 D); some tables give HF 1.91 D.
- Q45: key 4 needs Fe2O3 counted as basic, not amphoteric.

### P4-JA
Keys
- Q49: 3.00 to 6.00, and the question is reworded. It asked for the "number of planes" holding the most atoms in H2CSF4; there is only one such plane, so 3 could not be right. It now asks for the maximum number of atoms in one plane (C, S, 2 H, 2 axial F).
Questions and options
- Q35: REPLACED, key 1.50 kept. The old "U = k(delta l)^q, find q" with key 1.5 has no correct value for a pre-compressed spring. It now asks for U at 10 cm elongation of the same spring, taken as massless: F x + k x^2 / 2 = 1.50 J.
- Q5(C): "only Dhoni, Kohli & Rohit" to "exactly one of" (still false; the maximum is 122).
- Q8(A): the interval (-4/5, -15/3) was impossible; now (-4/5, -5/13). Still a wrong option.
- Q9, Q10: paragraph now says x is not 0 or 1/n.
- Q20(B): now "total contact force ... is along the normal" (the old "normal contact force is along the normal" said nothing).
- Q21(B): average velocity is "from time 0 to t".
- Q22: tower is "very high" (the particle is about 97 m below the start at 25/3 s); added sin 37 = 3/5.
- Q27: "before it is cut". Q30, Q31: ask for magnitudes.
- Q32, Q33: added frictionless surface and pulley, light string.
- Q34: added g = 10.
- Q40: removed the unit "M" from the two ratio options.
- Q44(D): the figure in the PDF showed "CH" for "CH3". The 3 was copied from the other half of the same figure.
- Q45(D): a symbol that showed as an empty box is typed as HClO4.
- Q54: says the CH4 is added to the original (undissociated) mixture.
- Q57: "Give only the integer part".
Grammar, wording or answer format only: Q1, Q2, Q3, Q4, Q11, Q12 and Q14 (two decimal places), Q17, Q24, Q25, Q26, Q28 ("break" to "brakes", units), Q38, Q42, Q43, Q47, Q48, Q55.
- Original figures from the PDF: Q20, Q24, Q26, Q27, Q28 to Q34, Q35, Q36, Q38, Q44 (B and D). Q14 rows typed in KaTeX.

## Teacher should check (P4-JA)
- Q49: agree with the new wording and key 6?
- Q35: happy with the replacement?
- Q34: key 2.50 cm includes the spring's own 0.5 kg (tension runs from 10 N to 15 N). A student who ignores it gets 5 cm.
- Q44(D): look at the corrected figure.
- Q55: key 4 counts N(SiH3)3, O(SiH3)2, N(GeH3)3 and SiF4.
- Q5(C) and Q8(A): agree with the edits?

### P6-JA
Keys: none changed. All 54 agree.
Missing or broken in the old page images (restored from the PDF)
- Q9, Q10: the equation log_(1/2)|sin x| = 2 - log_(1/2)|cos x| was missing.
- Q27, Q28: the paragraph (R = 10 cm, v0 = 2 m/s) and its figure were missing.
- Q48: the answer "9.00" was printed inside the question. Removed.
Questions and options
- Q4(C), (D): "tan x is" to "tan x can be".
- Q7(P): z >= pi/2 (impossible) to z >= pi/12.
- Q11: asks for the least positive value of x + y.
- Q21: says three uniform rods, each of mass M.
- Q25(B): S->5 to S->4. With F = 10 N the acceleration is 7.7, so no option was correct.
- Q30: added g = 10 (also shown in Q29). Q33: added g = 10, "light string", answer in m.
- Q31, Q32: added "neglect gravity". Q34: added tan 37 = 3/4.
- Q36: reworded (least value, over mass ratios, of the minimum speed for a jump).
- Q37(D): the sentence had a gap ("(CH3)2NH, and all"); added (CH3)3N, so it is still false.
- Q44: swapped List-II entries (4) and (5). (4) is now [SO4 2-] = 0.25 M and (5) is [Cl-] = 0.2 M. As printed, no option was correct.
- Q47, Q48: says N (in A, C) and S (in B, D) are the central atoms; Q48 counts every H on O as acidic.
- Q50: added molar volume 22.7 L/mol. Q53: volume in L. Q54: ppm as CaCO3.
- Grammar, wording or layout only: Q1, 5, 6, 8, 12, 16, 18, 19, 20, 22, 23, 24, 26, 29, 35, 38, 41, 42, 43, 45, 46, 49, 51, 52. Match lists are stacked for phones.
- Original figures from the PDF: Q19, 20, 21, 22, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 38 (three), 41, 53.

## Teacher should check (P6-JA)
- Q25, Q44, Q7: agree with the three corrections?
- Q47, Q48: keys 14 and 9 need the two counting rules now written in. Without "N and S are the central atoms" Q47 gives 44. Without NH2OH's H counted as acidic Q48 gives 10.
- Q23: key A,C is right. (D) is false: the referee's acceleration works out to about 2.32 m/s^2, not 64/30. Check that 64/30 was not meant to be the answer.
- Q27 and Q28 have the same answer, 31.25 cm (the highest splash is also the one that grazes the wheel). Consider replacing one.
- Q45: key 6 counts CO, OCl2 and R3PO as back bonding; CO and OCl2 are debatable.
- Q24: the figure writes mu_w as mu_omega; the text says so.

### P6-JM
Keys: no key letter or number changed. All 75 agree after the fixes below.
Questions and options that were wrong
- Q11: REPLACED. With theta = pi/3, sin(3 theta) = 0, so the printed sum was undefined. sin is now cos, and the options are -4, 4, -2, 2. Key A (-4).
- Q28: added theta <= 35 degrees. Above about 35.3 degrees the projectile hits the hemisphere before reaching 2 theta.
- Q32: REPLACED situation and option (C). The printed key (pi) does not follow. The ladder is now fixed inside a free shell, and (C) is "Zero (the shell only shifts)". Key C.
- Q56(B): "Salicylaldehyde" (same compound as A) to "p-Nitrophenol".
- Q60(A): "2,3-Dibromopentylbenzene" (also a valid name) to "(1,2-Dibromopentyl)benzene".
- Q64: removed "in nearest integer"; options 6.99, 3.45, 13.98 to 7.00, 3.50, 14.00 (value 6.997).
Missing data or clearer wording
- Q27: second particle starts from rest. Q33: axis through the pulley at the centre; masses released from rest on the platform.
- Q34: says vertical strings and 30 degrees. Q35: all clockwise, first time. Q38, Q48: added g = 10. Q44: added g = 9.8, "passes through".
- Q45: asks for the decrease. Q46: initial boat separation stated (needed for 6 m).
- Q49: "bend" to "bead", frame of the ring. Q50: "during acceleration" wording.
- Q14: tangents non-zero. Q21: a, b natural numbers. Q22: absolute difference.
- Q51: "d_xy + d_xy" to "two d_xy orbitals combine". Q66, Q68: volumes additive. Q69(D): "formed in the titration".
- Q9: lists relabelled P-S and stacked. Q63: lists stacked for phones.
- Grammar or wording only: the other stems.
- Original figures from the PDF, unedited (white behind transparency): Q26, 28-30, 32-36, 38, 40, 42, 43, 47-50, 59, 60, 62, 63 (four).

## Teacher should check (P6-JM)
- Q11: happy with the cos version? It is easy by periodicity.
- Q32: agree with the new situation and option (C)?
- Q28: agree with the 35 degree limit?
- Q53: key C. BF3 is taken as planar because of sp2 boron, not back bonding.
- Q63: key C needs the acetyl C=O counted as one of the six 2 degree carbons (and O-CH2 not counted).
- Q68(D): the cation total is exactly 1 M (Na+), so it is not "less than 1".
- Q72: key 3 counts OF4, NCl5 and CF6 2-.
- The printed solutions have slips (for example Q9 case x = -1, Q38 option B height, Q32). Do not hand them out unchecked.

### P7-2JA
Keys: none changed. All 48 agree.
Questions and options
- Q22: says the string is light and inextensible and the axis fixed; the particle is released from the level of the top of the cylinder, with the loop 2R below the cylinder (read from the figure).
- Q30: tunnel now described (semicircle on a radius, from the centre to the rim, smooth); the small disc enters along the tangent; the large disc is initially at rest.
- Q34: molecules relabelled (A)-(E) to (i)-(v) so they do not clash with the option letters. Key C.
- Q38(C): REPLACED. It said van der Waals forces in polar molecules are "mainly" dipole-dipole, which is not generally true (dispersion dominates in HCl). It now says dipole-dipole forces act in addition to London forces. (D) says "first ionisation". Key A,C,D kept.
- Q39: added the assumption that Ba(OH)2 neutralises only the acidic H and Al3+ does not react.
Missing data or clearer wording
- Q10: roots "not necessarily distinct" (they are 5, 5, -10 or the negatives).
- Q11: "smallest possible value(s) of a5 can be" to "smallest possible value of a5 is".
- Q21: dumbbell at rest on a smooth horizontal table (top view); the putty strikes and sticks to particle A.
- Q24: removed a broken sentence ("Express your answer in terms of..." with stray subscripts); added that the initial tension is less than Tmax.
- Q25, Q29: added g = 10. Q29: light string.
- Q27: axis perpendicular to the plane; two decimal places. Q28: horizontal force; two decimal places.
- Q32: light pulleys, starts at rest, constant F.
- Q35: added R, the units of V and T, and equal axis scales.
- Q42: NTP stated as 0 C, 1 atm.
- Q43, Q44, Q45: two decimal places. Q44: nitrogen (N2). Q45: "=" to an arrow, marked unbalanced.
- Q48: "DOU" to "degree of unsaturation".
- Grammar, wording or layout only: Q1, 2 (determinant named D_r for phone width), 3, 5, 7, 13, 14, 15, 16, 17, 18, 19, 20, 23, 26, 31, 36, 37, 40, 41, 46, 47.
- Original figures from the PDF, unedited (white behind transparency): Q17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 29, 30, 31, 32, 35 (four), 40, 46, 48.

## Teacher should check (P7-2JA)
- Q22: key A,C needs the particle to fall 8R. Confirm the figure means release from the level of the top of the cylinder.
- Q30: key 1 needs entry at the centre and exit at the rim. The figure draws the entry slightly off centre and the exit slightly inside the rim.
- Q38(C): agree with the new statement?
- Q39: agree with the added assumption?
- Q41(iv): counted as a correct order (textbook trend, mol/L). Some tables give BaCO3 a higher solubility in g/L, which would make the count 2.
- Q33: CH3F (about 1.85 D) and CH3Cl (about 1.86 D) are very close; (A) is false by textbook values.
- The printed solution to Q20 has a slip (sin for cos in one line). Do not hand it out unchecked.

### P10-2JA
Keys: none changed. All 54 stored keys match the PDF key page and agree after the edits below.
Edits that the answer depends on
- Q13: "from every point on the line" to "from points on the line that lie outside the ellipse" (the line cuts the ellipse, and inside points have no tangents).
- Q42: said Z = 116 and 119 "have not been discovered" (116, livermorium, has been). Sentence removed; [Uuo] written as [Og].
- Q47: added "treat polar molecules as stationary" (rotating dipoles go as 1/r^6, which would give 0).
- Q51: "soluble in aqueous NaOH" to "dissolve by forming a salt" (tert-butyl alcohol mixes with water, which would give 4).
- Q52: says to assign E/Z by CIP rules although the label is usually omitted in small rings.
- Q53: "40% of the incident photons eject" contradicted the work function; now "40% of those which have enough energy". "x x 10^18 ampere" to "x ampere".
Missing data or clearer wording
- Q1: the two ends of one latus rectum. Q5: p, q are positive integer values of k. Q12: reworded. Q16: tangents touch at Q and R.
- Q19: added g = 10. Q26: dW is work done by the gas. Q28: omega to omega0 (as in the figure), "linear momentum".
- Q29, Q31: a symbol that showed as an empty box is typed as l. Q30: says the compressed spring is released; asks for speed.
- Q34: final full stop dropped. Q36: "ideal massless pulleys, as shown" (the answer 7 needs the movable pulley in the figure).
- Q45: Ba = 138 to 137.
- Grammar, wording, typos or layout only: other stems. Q15 determinant is shrunk on phones so it fits.
- Original figures from the PDF, unedited (white behind transparency): Q19, 20, 22, 23, 25, 28, 29, 30, 31, 36, 37 (four), 38, 43, 47 (two), 48 (two), 49, 50, 51 (eight), 52.

## Teacher should check (P10-2JA)
- Q50: key 3 counts the C2 vinylic H (exchange by reversible addition of OD-) with the two H at C4. Some teachers accept only 2. Please check this one first.
- Q53: agree with the new wording? Key 0.
- Q52: key 4 takes y = 2 (Z). Agree with the added sentence?
- Q13, Q47, Q51: agree with the added conditions?
- Q1: key B kept. (D) is false: the radius is 3 root 5 / 4. If 3 root 5 / 2 was meant to be 3 root 5 / 4, (D) would be true too.
- Q38: keyed (D). (C) is false by textbook values, but O-S-O in SO2F2 and SO2Cl2 differ very little.
- Q48: key 5 counts (a), (b), (c), (e), (f). (h) is false because the difference drawn is pi* (gerade).
- Q28: the labels in the rod figure are small on a phone.

### P11-JM
Keys
- Q73: 5 to 4. Only (i), (iii), (iv), (v) are correct. (ii) is false (BeO is amphoteric) and (vi) is false (F2: HOMO is gerade, LUMO ungerade). The printed solution gives no working.
Questions and options that were wrong or could change the answer
- Q29: "radius r" to "radius R" (the options use R).
- Q46: "fixed distance h from the surface" to "fixed height h above the horizontal surface"; added g = 10 and tan 37 = 3/4.
- Q51(C): "lone pairs" to "total number of lone pairs" (7:5, so false). Counting lone pairs on Cl only gives 1:3, which made (C) a second right answer. Key B kept.
- Q66: added sigma = Zr/a and the missing factor e^(-sigma/3); "81a" to "81 a^(3/2)".
- Q74: "maximum wavelength ... orbit having maximum magnetic quantum number +3" to the de Broglie wavelength in the lowest orbit that allows m = +3, nearest integer (13.3, key 13). There is no maximum, since a higher n gives a longer wavelength.
Missing data or clearer wording
- Q27: added g = 10; alpha is "per degree C" (the figure prints only "degree C").
- Q32: says the angle theta is marked q in the figure.
- Q43, Q49: added g = 10.
- Q72: says to count stereogenic double-bond carbons as stereocentres (key 8 needs it).
- Grammar, wording or layout only: other stems (for example Q20 reordered, Q51 "central metal" to "central atom"). Match lists are stacked for phones. Q9(D) radical is set slightly smaller to fit a phone.
- Original figures from the PDF, unedited (white behind transparency; all-grey ones saved as greyscale): Q27, 28, 29, 30, 32, 33, 34, 35, 37, 38 (stem and four options), 40, 44, 46, 47, 48, 49, 50, 53, 54, 57 (four), 58(D), 64 (four), 67, 71, 72, 75.

## Teacher should check (P11-JM)
- Q73: agree with the new key 4? Please check this one first. If you want to keep 5, change (vi) to "gerade and ungerade respectively".
- Q51(C): agree with "total number of"?
- Q15: key D kept. Statement-1 is false only because cosec theta is negative for theta below 0. Make sure this trap is intended.
- Q9: (B) and (D) both map to (II); this is as printed and correct.
- Q66: agree with the added factors?
- Q74: agree with the new wording?
- Q44: key B checked by a force balance on the three logs.

### P11-JA
Keys: none changed. All 54 agree after the edits below.
Edits that the key depends on
- Q9: "real and different roots" now covers all 2n roots; added a_n not 0.
- Q11: says the centres are on opposite sides of AB and PQ is the part of the line of centres inside both circles.
- Q22: graph (C) is now captioned "After the whole rope has come on to the table". While any part hangs and the rope moves, a is not constant, so (C) could not be right as printed. The figure is unchanged.
- Q29: added g = 10 and "treat the roll as a uniform solid cylinder" (needed for 3 s).
- Q36: "net work done by the engine" to "net work done on the gas". The cycle as described runs as a refrigerator.
- Q40: "Which is/are identical compounds" to "which pair(s) represent identical compounds".
- Q48: ClO2 REPLACED by BF3 (B underlined). ClO2 hybridisation is disputed; x = 5, y = 2, key 3 kept.
Missing data or clearer wording
- Q1: "which must be true". Q5: identity holds for every positive integer x. Q10: solutions in [0, 2 pi).
- Q19: soap bubbles, figure not to scale. Q20: g = 10, sin 37 = 3/5. Q23: sunlight falls on the inner sphere (was "inner shell").
- Q25: neglect gravity. Q27: water level and pressure described; asks for the minimum value.
- Q30: g = 10, force applied from t = 0, light smooth pulley. Q31: inextensible rope. Q32: viscosity of air neglected.
- Q33: note that the lower point labelled 3 in the figure is point 4 (figure unedited). Q34: g = 10, tan 37 = 3/4.
- Q43(B): now "greater impulse per collision". Q45: "compounds" to "species" in D. Q46: Q and S reworded; square brackets removed.
- Q49: optical purity is in favour of (S). Q52: says atoms end in the first excited state. Q53: "radial part".
- Grammar, wording or layout only: other stems. Q47: a symbol that showed as an empty box is typed as Al3+.
- Original figures from the PDF via pdfimages, unedited (white behind transparency): Q19, 20, 22 (stem and four), 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 39 (four), 40 (eight), 41 (stem and four), 42, 50 (eight), 51.

## Teacher should check (P11-JA)
- Q22: agree with the new caption on (C)? Check this one first. The other choice is to leave (C) as printed and change the key to A,B.
- Q48: agree with BF3 in place of ClO2?
- Q36, Q29: agree with the new wording?
- Q40(B): key A,B,D is right. The left carbon carries two CH3 groups, so it is not a stereocentre even though it is drawn with wedge and hash. Expect student doubts.
- Q25: key B,D. CD is in tension at T0/2 (numerical frame analysis, bending only). The printed solution gets 2 T0/3 by a method that is not valid.
- Q41: key A takes gauche ethylene glycol as more stable than anti (hydrogen bond).
- Printed solutions have faults. Do not hand them out unchecked: Q21 shows text about blood cells; Q22 says the motion for F < mg has uniform acceleration.

## Site fix
- index.html: the numerical answer box was shrunk to 20px by the tick-box style, hiding typed digits (seen on iPad). Fixed; inputs are also forced to light colours.

## Teacher should check (P2-2JA)
- Q36 and Q37: agree with the two new keys?
- Q31: happy with the added tower?
- Q38: key A,D kept.
- Q42: (C) is false and (D) true only if "last electron" means aufbau order (Zn 3d, Cr 3d).
- Q51: key 4 counts [SbBr6]3- as sp3d3. It is often taught as a regular octahedron (inert pair), so consider replacing it.
- Q52: key 1 counts only lattice formation; every electron gain step of N is taken as endothermic.
- Q53: key 1 means XeF6 only.

## Teacher should check (P1-JA)
- Q13: happy with the added sin 53° hint?
- Q35: confirm the missing symbol was Tl (thallium). The key 3 (Os, Tc, Ta) fits.
- Q36: key 1 takes x = 3 (Br, Cl, I), y = 5 (Be, Mg, Ca, Sr, Ba); Li, Na, Rb, Cs sit on peaks and count in neither.
- Q29: (A) is keyed false because group VIII (and the later zero group) had no A/B subgroups.
- Q30: (B) is keyed true by the textbook rule metallic radius > covalent radius.

### P4-JM (Q1-25)
- No keys changed, no options changed.
- Q9(D): added "take alpha, beta, gamma positive real" (otherwise a^3/9c has no minimum of 3).
- Q15: Statement 2 now says "any n positive numbers" (for two numbers it was true, against key C).
- Grammar or wording only: Q2, Q5, Q8 (p(x) to P(x)), Q9 (lists merged into one table), Q15, Q16, Q20, Q21, Q22, Q24.
- Original figure from the PDF: Q2.

## Teacher should check (P4-JM)
- Q9: agree with the added condition? Option II ("prime number") and IV ("3") overlap with I; only option A fits.
- Q15: agree with the new Statement 2?

### P4-JM (Q51-75, Chemistry)
- All key letters and numbers unchanged; three questions fixed to fit them.
- Q64(B): 1891 to 1904 (solution mass 2004 g, minus 100 g oleum).
- Q65(C): 0.31 to 0.33 (O = 0.50 g in 1.50 g).
- Q66: AgCl 24.51 g to 25.19 g (24.51 g gives a negative amount of CaCl2).
- Q69: reworded to "neither ... nor" so only (B, C) fits.
- Q56, Q68 (Assertion/Reason renamed Statement-1/2), Q72, Q75 (nearest integer): clarified.
- Grammar or wording only: the other stems.

## Teacher should check (P4-JM Chemistry)
- Q64, Q65, Q66: agree with the new values?
- Q58(A): "dipole directed from O to C" uses the chemistry convention (positive to negative end).

### P4-JM (Q26-50, Physics)
Keys
- Q43: B (mg/2) to D (3mg/2). Horizontal force on the wedge is 3mg sin(t)cos(t), maximum 3mg/2 at 45 degrees.
Questions and options
- Q34(B): now P-(2,4); Q-(1,4); R-(3); S-(1,4). Before, P missed 4 and S missed 1. Key B kept. Row S no longer says "is mgh in magnitude".
- Q28: added g = 10. Q48: added g = 10 and the unit m.
- Q32: added smooth surfaces, light string and pulley.
- Q43: asks for the limiting friction force needed for the wedge to stay at rest.
- Q45: says the free end of the spring is held fixed once the block starts to move.
- Q47: "horizontally" defined as zero vertical velocity; says Q has the same z coordinate as P (needed for key 5, as in the printed solution); added g = 10.
- Grammar, wording or units only: the other stems.
- Original figures from the PDF: Q26, 28-36, 38, 40-45, 47, 49.

## Teacher should check (P4-JM Physics)
- Q43: agree with the new key D?
- Q34: agree with the new option B?
- Q47: the figure has two 10 m labels. The answer uses no sideways (z) displacement. Check the figure does not mislead: a student who takes one 10 m as a z offset gets 4.875 or 5.125.

### P5-1JA
Keys: none changed.
Questions and options
- Q18: added g = 10 and sin 37 = 3/5; asks for the magnitude.
- Q19: now asks for the full range of u for the semicircle over the top (10m stays on the floor). Before, option B was also a sufficient range and a "complete circle" is impossible on a floor.
- Q20: now asks for the least possible speed. With "initial speed unknown, velocity can be", options A (4) and D (100/3) were also possible. Key C (3) kept.
- Q21: "v^2 > gR" moved from the stem into (C), because (D) takes v^2 = gR.
- Q22: W is the magnitude of the work. (D), printed as the (C) expression followed by a stray mu, is typed with mu^2 (still wrong).
- Q24: added sin 37 = 3/5.
- Q25: says the spring starts at natural length, and to pick every statement true at some instant of that situation.
- Q26: ADDED the track shape y^2 = x (it was missing; taken from the printed solution). Added g = 10.
- Q27: added g = 10 and sin 37 = 3/5.
- Q29: says the object is solid.
- Q30: says the velocity is the child's, relative to the plank; asks for speed.
- Q32: asks for the total force (including weight); A has unit 1/m; the bead's mass is M.
- Q34(iii): a symbol that showed as an empty box is typed as AlI3.
- Q36: product "Na2S4O" to Na2S4O6; says thiosulphate and periodate do not react with each other; equations marked unbalanced.
- Q41(3): "can not be" to "is not an example of it".
- Q45: REMOVED ClO2 from the list. With it, x = 6 and y = 3 give 3, not the keyed 2 (ClO2 hybridisation is also disputed). Now x = 5, y = 3.
- Q46: "Perphosphoric acid" to "peroxomonophosphoric (perphosphoric) acid".
- Grammar, wording or typos only: Q4, Q5, Q7, Q8, Q10 (t1 to ti in the sums), Q13, Q23, Q28 (lists stacked for phones), Q31, Q37, Q43, Q48 (BaCI2 to BaCl2), match-question stems.
- Original figures from the PDF: Q17, 19, 20, 23, 24, 25, 26, 27, 29, 31, 32.

## Teacher should check (P5-1JA)
- Q20: agree with "least possible speed"? Strictly, 3 m/s is the limit as the initial speed tends to zero.
- Q45: agree with removing ClO2? The other choice is to restore it and change the key to 3.
- Q26: confirm the track was meant to be y^2 = x (key A needs it).
- Q25: key B reads each List-I entry as "may be true at some such instant".
- Q37(C): kept as incorrect. CMe3- can have 5 or 6 atoms in a plane (sources differ), never 7 like B(OH)3.
- Q43: key D needs ZnCl2(aq) as printed. The PDF solution writes ZnCl2(s), which would add (3) to P.
- Q34(ii): treated as correct (textbook order); the MgF2 and AlF3 values are close.

### P5-2JA
Keys
- Q34: 0.30 to 0.33. e = tan 30 / tan 60 = 1/3; the printed solution rounds it to 0.3. Now asks for two decimal places.
- Q49: 34.71 to 34.70~34.72 (value 34.71; this only widens what is accepted).
Questions and options
- Q2: added a is not 0; says the sum is over the three pairs of roots.
- Q9(B), (C): "exactly 2".
- Q12, Q13: added "a zero or negative base is allowed wherever the power is a real number". Keys 5 and 6 need it; with a positive base only, the answers would be 3 and 2.
- Q19: (A) printed as "mv^0", now mv^2; asks for the energy just after the thread is taut.
- Q20: water speed is the same everywhere; boat goes outward from the inner to the outer bank.
- Q21: added that the line through B is not the ground. With 100 m as a height above ground, the balls land before they can collide (they would meet about 67 m below it).
- Q22: "anticlockwise (seen from above)".
- Q23: added theta > 45 degrees (needed for a positive m1) and "not to scale".
- Q24: a missing length symbol typed as l; "maximum angle of 60 degrees"; (D) says "point mass".
- Q25(C), (D): "mechanical energy" to "kinetic energy".
- Q26: the enemy's 3V/2 is now relative to the ground (read as relative to the warrior, B was also true); launch speed and 60 degrees are relative to the warrior; same launch and landing height; (D) "horizontal distance".
- Q30, Q31: both balls have speed v0 (the text used v and v0).
- Q32: added "released from rest at the instant shown".
- Q35: "upside down" to "with its apex on top"; added g = 10.
- Q39(A), (B), (D): options now say "decrease".
- Q43: states the molar volume and conditions behind 5.675 vol.
- Q45(A): now "counting terminal atoms also". (C): "oxidation statement" to "oxidation state".
- Q48, Q49: added the bond angle formula, which was missing from the paragraph; Q49 says the equatorial hybrids are s and p only; "OMR" wording changed.
- Asks for two decimal places: Q28, Q29, Q30, Q31, Q34, Q49. Q28 lost the unit "m/s" (it is a ratio).
- Layout only: Q16 (series named S), Q17 (split into N and D), Q10, Q11 (line spacing).
- Grammar, wording or typos only: other stems.
- Original figures from the PDF, unedited: Q19, 20, 21, 22 (stem and four options), 23, 24, 25, 27, 28, 29, 30, 31, 32, 34, 35, 36, 38, 50.

## Teacher should check (P5-2JA)
- Q34: agree with 0.33?
- Q21: agree with the "not the ground" sentence? The other fix is new speeds and a new figure.
- Q12, Q13: happy to allow zero and negative bases? Otherwise change the keys to 3 and 2.
- Q26: agree with the reading of 3V/2? Key C, D depends on it.
- Q24: key B kept. (A) prints (9/4) root(gl/2); the true speed is (9/2) root(gl/2), so (A) is false. If it was meant to be correct, change 9/4 to 9/2 and the key to A,B.
- Q7: key A,C kept. b is shared by both equations, so b < 2; the maximum in (B) and the minimum in (D) are then never attained. Both stay false. The printed solution ignores this.
- Q45: (A) is true only if terminal O atoms count. (D) takes C3O2 as linear (textbook); the gas molecule is slightly bent.
- Q22: key D. A and D differ only in the direction in which the water leaves the pipe, so check that students can see it on a phone.

### P10-1JA
Keys: no stored key changed. All 54 agree after the fixes below.
Questions and options that were wrong
- Q10(B): "IV -> P,S" to "IV -> P,T". S (a^2+b^2+c^2-ab-bc-ca) is not a factor for m=1, n=4, so no option was correct.
- Q44: (P) IF6- REPLACED by IF7. List-II (1) now reads "at least one lone pair, and no lone pair is at an axial position". Options (A), (B) now give P -> 2,3,4. Key B kept. The printed key gave IF6- properties 1,2,4 (it left out dz2, and IF6- has no clear axial positions).
- Q51: "period containing Bridging elements" to "third period" (bridge elements usually means the second period, where no element fits).
- Q52: removed "x 10^-1". The equivalent weight is 82, so as printed x would be 820.
Missing data or clearer wording
- Q20: "identical" wheels that roll without slipping. Q23: the ball is snapped off and all the elastic energy heats the wire.
- Q32, Q35: added g = 10. Q35: upper ends of the wires are fixed.
- Q33: answer to the nearest integer (value 5.04). Q54: nearest integer (value 3.02).
- Q34: distance is measured from P.
- Q42(A): "V has three real roots" to "V can have three real roots".
- Q49: says to take the observed dipole moment as the mole-fraction weighted average.
- Grammar, wording, units or layout only: other stems (for example Q19 "if" to "is", Q37 "GI" written out). Match lists are stacked for phones.
- Original figures from the PDF, unedited (white behind transparency): Q19, 20, 22, 23, 24, 26 (four), 27, 28 (four), 29, 30, 31 (two), 32, 33, 34, 35, 37 (four), 38 (four), 43 (eight), 47, 48 (eight).

## Teacher should check (P10-1JA)
- Q44: agree with IF7 and the new statement (1)? Please check this one first.
- Q10(B), Q51, Q52: agree with the three corrections?
- Q49: key 8 D needs a simple average. Physically mu^2 is averaged, which gives 4 D, and 8 D is not realistic for this molecule. Consider changing the key to 4 and dropping the added sentence.
- Q39: (B) is keyed as a true statement (LUMO of N2+ is pi*), taking the half-filled sigma orbital as the HOMO.
- Q50: key 6 counts NH4SO3F, PCl6-, HNC, HNO3, CO, NO2Cl; S=O bonds are not counted as coordinate.
- Q25(I): the value is 2.15 kJ, matched to 2 kJ (the question says "close approximation").

## Not yet checked
- Previewed in headless Chromium with a local copy of KaTeX (site loads 0.16.9 from cdnjs). Not tried on the live site or a real phone.
- Update CHECKLIST.md after every batch.

## Extraction notes
- `pdfimages -png -p -f A -l B` numbers each mask right after its image (n, n+1). Some images have no mask (P7-1JA Q48); check with `pdfimages -list`.
- In the Allen PDFs most equations are small images, so read rendered pages, not pdftotext output.

### P7-1JA
Keys
- Q38: A,C,D to B,C,D. The product is H3PO4, so (B) is true and (A) (PO4 3- in acid) is not. The printed solution also supports B,C,D.
Questions and options
- Q21: added "At the instant considered, the block is moving up the incline". Without this, friction on the block acts up the plane and no option is right.
- Q22: says both angular velocities are constant, in the senses shown; (C) is relative to the contact point of the hollow cylinder.
- Q24: added g = 10 and "for (Q) and (R), take the largest h"; option (D) "P -> 3,3" to "3".
- Q37: BeCl2 is "monomer, vapour state"; Ga2Cl4 is "solid".
- Q40: says the x-axis is the internuclear axis; (Q) pi 2py, 2px to pi 2py, 2pz; option (C) now lists every true match (P-1,3,5; Q-1,2,5; R-1,4,5; S-1,5), key C kept; (D) replaced with a near-miss (R-2,4,5).
- Q42: List-II (2) "Acidic hydrogen" to "An acidic O-H group" (camphor has alpha hydrogens).
Missing data or clearer wording
- Q20(D): "on A and on B is each zero" (the net work on A and B together is zero).
- Q23: released from opposite points of the rim; a mass leaving the rim moves freely.
- Q26: (Q) projected horizontally, O1 falls from rest; (R) projected vertically relative to the trolley; (S) trolley starts from rest at release.
- Q28: added g = 10 and "from rest". Q29: rope does not slip. Q31: planes are smooth.
- Q38: smallest coefficients; "one formula unit" in (C). Q45: cooled before KOH; answer in mL.
- Grammar, wording or layout only: Q1, 2, 5, 6, 8, 11, 14, 15, 33, 36, 41, 43, 44, 48. Match lists are stacked for phones.
- Original figures from the PDF: Q17, 18, 19, 20, 21, 22, 23, 24, 25, 26 (four), 27, 28, 29, 30, 31, 32, 35 (four options), 36, 42 (four), 48.

## Teacher should check (P7-1JA)
- Q38: agree with the new key B,C,D?
- Q21: agree with the "moving up" sentence? The other fix is F = 74 N (from rest) with the same options.
- Q40: agree with the new statement (Q) and options (C), (D)?
- Q24: key A takes h = 2 m for (Q) and (R); the added sentence says so.
- Q37: (D) is counted as a correct statement (so not ticked) because each B in B2Cl4 is planar and monomeric BeCl2 is linear.
- Q46: key range 6.00 to 6.20 kept (exact 6.15).

### P8-1JA
Keys: none changed. All 51 agree.
Questions and options that were wrong
- Q14: "C is a mirror image of point C" to "C' is the mirror image of C".
- Q18(D): the factor x was missing; now x root(m1 k)/(m1+m2). Still a wrong option.
- Q21: "width t, thickness b" to "width b, thickness t". As printed, the answer is pi^2 Y t b^3 / 6l, which was not among the options.
- Q30: h = l/root n used a small l while the stick is L. Now L/root n.
- Q51: "AgNO" to AgNO3 in the last line.
Missing data or clearer wording
- Q6: (A), (B) say "unequal positive integers"; (C), (D) say a1, a2, a3 may be any real numbers (with integers the largest a3 is 7).
- Q10: (Q) "A value of c"; (R) "can be".
- Q22: walls are rigid. Q23: lateral surface insulated; (D) says which way we move.
- Q25: says B's surface just touches the string as it falls (the old sentence read the other way round).
- Q26: side a stated; torques are about the centre of the plate.
- Q38: "all three valves are opened".
- Q41(A), (D): "may be" in both.
- Q42(3): "Change" to "Charge".
- Q45: for phosphorus, M is the molarity of P atoms (per mole of P4 the answer would be 3M).
- Q50: diluted with water; molarity is "half" (was "almost half"); asks for the integer closest to X/13.
- Grammar, wording or layout only: other stems. Match lists are stacked for phones.
- Original figures from the PDF, unedited (white behind transparency): Q18, 19, 22, 23, 24, 25, 26, 27, 29, 30, 32, 33, 36 (four), 37, 38, 40 (A, D), 41, 42 (four), 44 (six), 48.
- Q40(B) was a picture of a formula; typed.

## Teacher should check (P8-1JA)
- Q21: agree with swapping width and thickness?
- Q32: alpha = 12 x 10^-4 per deg C is about 100 times a real metal. Kept, because key 5 (cm) needs it.
- Q46: key 4 counts Al(CH3)3 as non-planar (its H atoms). If only the AlC3 skeleton is meant, the count is 3; the real compound is a dimer. Consider naming Al2(CH3)6.
- Q39(D): kept as true (usual textbook statement).
- Q40(D): taken as no hyperconjugation (no alpha C-H); C-C hyperconjugation is ignored.
- Q42(Q): the charge is also shared by the ring O; "two carbon atoms" counts carbons only.
- Q6(C): key B,C kept; agree with the new wording?
- The printed solutions have slips (for example Q9). Do not hand them out unchecked.

### P8-2JA
Keys: none changed. All 51 agree.
Questions and options that were wrong or unclear enough to affect the answer
- Q3: L3 was printed "y + 2 =" with nothing after it; now y + 2 = 0.
- Q5: R and S must be distinct (otherwise the common chord, R = S = Q, also gives PS = PR).
- Q6: the family (x+y-1) + L(2x-y+4) = 0 can never give the needed line 2x-y+4 = 0. Now mu(x+y-1) + L(2x-y+4) = 0.
- Q20: Young's modulus 2 x 11^11 to 2 x 10^11; added "neglecting the weight of the wire".
- Q22: rods "joined side by side" to "joined end to end"; the question now asks which graphs are correct.
- Q23(A): now says the CM acceleration is down at first and then STAYS up until maximum height (false: it is down, up, down). The old "initially down then up" could be read as true.
- Q26: "rate of heat absorption" to "net rate at which heat flows out of the rod". 40 W enters and 120 W leaves, so the rod absorbs -80 W. Key 80 kept.
- Q37: the stem said YBa2Cu3O7-x itself won Bednorz and Muller the prize, with a 1986 date. It now says it belongs to the family of superconductors for whose discovery they won the 1987 Nobel Prize.
- Q41(B): "Total number of lone pair is 3" to "in the whole ion" (there are 3 on the central atom, 9 in the ion). Stem says "statement(s)".
Missing data or clearer wording
- Q12: E and F are the second intersections.
- Q14: a, b, c are natural numbers.
- Q18: added latent heat of steam 540 cal/g.
- Q29: neglect sizes of balls and air resistance. Q31: added g = 10. Q33: added g = 10 and cos 37 = 0.8.
- Q40(A): "net number of electrons"; equation marked not balanced.
- Q46: "do not count hyperconjugation structures".
- Q49: says the distribution is hypothetical and symmetric, and that the grid spans 0 to 10^4 m/s.
- Grammar, wording, units or typos only: other stems. Each paragraph is repeated in both of its questions.
- Original figures from the PDF, unedited (white behind transparency): Q19, 21, 22 (stem and four graphs), 23, 24(D), 25, 26, 29, 31, 32, 33, 34, 35, 39 (four), 42, 43, 46, 47, 49.

## Teacher should check (P8-2JA)
- Q26: agree with "net rate of heat flowing out"? The printed solution has the sign reversed.
- Q23: agree with the new option (A)? Key B,C kept.
- Q6: agree with the added mu?
- Q37: happy with the corrected history sentence?
- Q22(D) and (C) are the keyed graphs; check they are readable on a phone.
- Q29: 9h is the limit as m1/m2 tends to 0; key 9 reads "maximum" that way.
- Q49: a real speed distribution is not symmetric; the question works only as a hypothetical one.
- Q51: key 9 counts PBr6- as non-existent and PCl6-, SiF6 2- as existing.
- Printed solutions have slips (Q26 sign, Q28 and Q29 working). Do not hand them out unchecked.

### P9-JA
Keys: none changed. All 54 agree after the edits below.
Edits that the key depends on
- Q6: "passes through point of intersection" to "both points of intersection".
- Q21: says the spring and string are one loop, so cutting either removes both; added mass 2 kg, g = 10, sin 37 = 3/5. Without this, (C), (D) do not follow.
- Q25: (D) now reads "+ mv0^2/2" (it is false only because of the sign). Added rigid walls, zero initial force, "till the block stops" in (B).
- Q44: now "pairs ... at least one of the two compounds" (C3N3Cl3 has no coordinate bond, yet (B) is keyed).
- Q54: (i) "non bonding electrons" to "lone pairs" (CO has 4 non-bonding electrons, which gives 5, not 3); (iv), (v) now say all MOs from 1s, 2s, 2p, filled or empty.
Missing data or clearer wording
- Q9, Q14 reworded. Q19: a is not equal to b. Q20: cart rolls freely, released from rest, "first maximum compression of the right spring".
- Q22: P to P0, massless piston. Q24: smooth rod plane, sin 37 = 3/5. Q28: states 2 and 4 have equal volume. Q30: asks for magnitude. Q31: removed cone radius h.
- Q33: air diatomic, g = 10. Q34: surroundings at 0 K, symbol l typed. Q35: g = 10, smooth pulley, distance is the spring length.
- Q41: "per mole, magnitudes". Q46: constant temperature. Q48: nearest integer. Q52: "net effect".
- Grammar, wording, typos or notation only: other stems (for example Q26 v to V).
- Original figures from the PDF, unedited (white behind transparency): Q16, 19, 20, 21, 22, 24, 25, 26, 28, 30, 31, 32, 33, 35, 36, 41 (four), 42 (four), 43 (three), 46, 47, 50 (six), 51 (nine), 52 (ten), 53.

## Teacher should check (P9-JA)
- Q21: agree with the "one loop" sentence?
- Q54: agree with the new wording? The printed solution uses A=2, B=2, C=0, D=5, E=6.
- Q25: (A) is false because there are two walls (retardation is 2 mu Y A alpha t / m).
- Q40(D): true by a very small margin (S-F eq about 153.9 pm in SOF4, 154.5 pm in SF4); an older SOF4 study gives 155.2 pm.
- Q43(C): keyed false by the textbook steric-inhibition rule; I found no measured pKa pair to confirm it.
- Q43(B): the first anion in the figure has a CH2 before the charge, so it is not conjugated. The key needs that; check students can see it.
- Q44(D): P4S10 is taken to have P=S double bonds, not coordinate bonds.
- Q48: 0.99 V (22.4 L) or 1.00 V (22.7 L); both round to 1.
- Q51: 1,2-dihydronaphthalene is counted as aromatic.

### P9-JM
Keys: no key letter or number changed. All 75 agree after the edits below.
Questions and options that were wrong
- Q14: second equation "(a+1)^3 x + (a+2)y = a+3" to "(a+1)x + (a+2)y = a+3". With the cube the printed solution does not apply.
- Q47: "thermally isolated" vessel to walls kept at 300 K. In an isolated vessel the falling partition heats the gas, so 6 m does not follow.
- Q53: option (D) "Both 1 and 3" to "Both (A) and (C)"; stem reworded (TlCl3 contains Tl(III), TlI3 does not).
- Q59: option (A) REPLACED, "Methyl chloride" to "tert-Butyl chloride". The bridgehead cation in (C) is more stable than CH3+, so key A was wrong as printed.
- Q60(A): "III > II > I > II" to "III > II > I > IV" (still a wrong option).
Missing data or clearer wording
- Q3: the fixed point is not on an axis and is not the origin.
- Q8: says three normals. Q24: "non-similar" triangles.
- Q26: added latent heat of steam 540 cal/g.
- Q30: tube is open at both ends, then the upper end is closed.
- Q34(S): ring rotates about its axis. Q41: uniform rod, wall and floor named. Q42: axis named PQ.
- Q49: "nearest integer"; ignore vibration.
- Q52: block and subshell sentence reworded. Q57: stem reworded. Q58: R = methyl. Q72: lone pairs "on the central atom".
- Q65: Graham's law sentence reworded.
- Q9: List-I relabelled P-S. Q9, Q34, Q55, Q63: lists stacked for phones.
- Symbols that showed as empty boxes are typed: Q6 (lambda), Q33 (gamma), Q37 (ln).
- Grammar, wording, units or layout only: other stems.
- Original figures from the PDF, unedited (white behind transparency), 44 images: Q7, 27, 32 (stem and four options), 35, 37, 38 (stem and four), 41, 42, 44, 45, 46, 47, 48, 50, 57 (A, B, D), 60 (four), 61 (four), 62, 66, 67, 68, 73 (seven).

## Teacher should check (P9-JM)
- Q59: agree with tert-butyl chloride? The other choice is to keep methyl chloride and change the key to C.
- Q47: agree with the constant-temperature walls? Key 6.
- Q61: key D (cyclopentadienone and tropone) is right. (C) is taken as a correct order (textbook values); measured C-Cl lengths of 1-chloropropene and chlorobenzene are nearly equal.
- Q57: (A) is C4H6O4 and (C) is C4H2O4, so only (B) and (D) fit the formula. Kept as an intended trap. Without the formula, (C) is the strongest acid.
- Q65: key 48 mL uses a fixed 4 : 1 effusion ratio (the exact integration gives about 47.9).
- Q73: key 4 counts (iii), (iv), (v), (vii); (v) uses the textbook order CH3 > CD3 > CT3.
- Printed solutions have slips. Do not hand them out unchecked: Q12 (the collinear-points method gives 7/8; reflect B in y = x + 2 to get 13/20), Q23 (writes root 21 for root 20), Q30 (gets 0.135 m; 0.1 m is right), Q35 (writes 0.3 g; 0.03 g is right).

## Site fix
- index.html: the numerical answer box was shrunk to 20px by the tick-box style, hiding typed digits (seen on iPad). Fixed; inputs are also forced to light colours.

## Teacher should check (P2-2JA)
- Q36 and Q37: agree with the two new keys?
- Q31: happy with the added tower?
- Q38: key A,D kept.
- Q42: (C) is false and (D) true only if "last electron" means aufbau order (Zn 3d, Cr 3d).
- Q51: key 4 counts [SbBr6]3- as sp3d3. It is often taught as a regular octahedron (inert pair), so consider replacing it.
- Q52: key 1 counts only lattice formation; every electron gain step of N is taken as endothermic.
- Q53: key 1 means XeF6 only.

## Teacher should check (P1-JA)
- Q13: happy with the added sin 53° hint?
- Q35: confirm the missing symbol was Tl (thallium). The key 3 (Os, Tc, Ta) fits.
- Q36: key 1 takes x = 3 (Br, Cl, I), y = 5 (Be, Mg, Ca, Sr, Ba); Li, Na, Rb, Cs sit on peaks and count in neither.
- Q29: (A) is keyed false because group VIII (and the later zero group) had no A/B subgroups.
- Q30: (B) is keyed true by the textbook rule metallic radius > covalent radius.

### P4-JM (Q1-25)
- No keys changed, no options changed.
- Q9(D): added "take alpha, beta, gamma positive real" (otherwise a^3/9c has no minimum of 3).
- Q15: Statement 2 now says "any n positive numbers" (for two numbers it was true, against key C).
- Grammar or wording only: Q2, Q5, Q8 (p(x) to P(x)), Q9 (lists merged into one table), Q15, Q16, Q20, Q21, Q22, Q24.
- Original figure from the PDF: Q2.

## Teacher should check (P4-JM)
- Q9: agree with the added condition? Option II ("prime number") and IV ("3") overlap with I; only option A fits.
- Q15: agree with the new Statement 2?

### P4-JM (Q51-75, Chemistry)
- All key letters and numbers unchanged; three questions fixed to fit them.
- Q64(B): 1891 to 1904 (solution mass 2004 g, minus 100 g oleum).
- Q65(C): 0.31 to 0.33 (O = 0.50 g in 1.50 g).
- Q66: AgCl 24.51 g to 25.19 g (24.51 g gives a negative amount of CaCl2).
- Q69: reworded to "neither ... nor" so only (B, C) fits.
- Q56, Q68 (Assertion/Reason renamed Statement-1/2), Q72, Q75 (nearest integer): clarified.
- Grammar or wording only: the other stems.

## Teacher should check (P4-JM Chemistry)
- Q64, Q65, Q66: agree with the new values?
- Q58(A): "dipole directed from O to C" uses the chemistry convention (positive to negative end).

### P4-JM (Q26-50, Physics)
Keys
- Q43: B (mg/2) to D (3mg/2). Horizontal force on the wedge is 3mg sin(t)cos(t), maximum 3mg/2 at 45 degrees.
Questions and options
- Q34(B): now P-(2,4); Q-(1,4); R-(3); S-(1,4). Before, P missed 4 and S missed 1. Key B kept. Row S no longer says "is mgh in magnitude".
- Q28: added g = 10. Q48: added g = 10 and the unit m.
- Q32: added smooth surfaces, light string and pulley.
- Q43: asks for the limiting friction force needed for the wedge to stay at rest.
- Q45: says the free end of the spring is held fixed once the block starts to move.
- Q47: "horizontally" defined as zero vertical velocity; says Q has the same z coordinate as P (needed for key 5, as in the printed solution); added g = 10.
- Grammar, wording or units only: the other stems.
- Original figures from the PDF: Q26, 28-36, 38, 40-45, 47, 49.

## Teacher should check (P4-JM Physics)
- Q43: agree with the new key D?
- Q34: agree with the new option B?
- Q47: the figure has two 10 m labels. The answer uses no sideways (z) displacement. Check the figure does not mislead: a student who takes one 10 m as a z offset gets 4.875 or 5.125.

### P5-1JA
Keys: none changed.
Questions and options
- Q18: added g = 10 and sin 37 = 3/5; asks for the magnitude.
- Q19: now asks for the full range of u for the semicircle over the top (10m stays on the floor). Before, option B was also a sufficient range and a "complete circle" is impossible on a floor.
- Q20: now asks for the least possible speed. With "initial speed unknown, velocity can be", options A (4) and D (100/3) were also possible. Key C (3) kept.
- Q21: "v^2 > gR" moved from the stem into (C), because (D) takes v^2 = gR.
- Q22: W is the magnitude of the work. (D), printed as the (C) expression followed by a stray mu, is typed with mu^2 (still wrong).
- Q24: added sin 37 = 3/5.
- Q25: says the spring starts at natural length, and to pick every statement true at some instant of that situation.
- Q26: ADDED the track shape y^2 = x (it was missing; taken from the printed solution). Added g = 10.
- Q27: added g = 10 and sin 37 = 3/5.
- Q29: says the object is solid.
- Q30: says the velocity is the child's, relative to the plank; asks for speed.
- Q32: asks for the total force (including weight); A has unit 1/m; the bead's mass is M.
- Q34(iii): a symbol that showed as an empty box is typed as AlI3.
- Q36: product "Na2S4O" to Na2S4O6; says thiosulphate and periodate do not react with each other; equations marked unbalanced.
- Q41(3): "can not be" to "is not an example of it".
- Q45: REMOVED ClO2 from the list. With it, x = 6 and y = 3 give 3, not the keyed 2 (ClO2 hybridisation is also disputed). Now x = 5, y = 3.
- Q46: "Perphosphoric acid" to "peroxomonophosphoric (perphosphoric) acid".
- Grammar, wording or typos only: Q4, Q5, Q7, Q8, Q10 (t1 to ti in the sums), Q13, Q23, Q28 (lists stacked for phones), Q31, Q37, Q43, Q48 (BaCI2 to BaCl2), match-question stems.
- Original figures from the PDF: Q17, 19, 20, 23, 24, 25, 26, 27, 29, 31, 32.

## Teacher should check (P5-1JA)
- Q20: agree with "least possible speed"? Strictly, 3 m/s is the limit as the initial speed tends to zero.
- Q45: agree with removing ClO2? The other choice is to restore it and change the key to 3.
- Q26: confirm the track was meant to be y^2 = x (key A needs it).
- Q25: key B reads each List-I entry as "may be true at some such instant".
- Q37(C): kept as incorrect. CMe3- can have 5 or 6 atoms in a plane (sources differ), never 7 like B(OH)3.
- Q43: key D needs ZnCl2(aq) as printed. The PDF solution writes ZnCl2(s), which would add (3) to P.
- Q34(ii): treated as correct (textbook order); the MgF2 and AlF3 values are close.

### P5-2JA
Keys
- Q34: 0.30 to 0.33. e = tan 30 / tan 60 = 1/3; the printed solution rounds it to 0.3. Now asks for two decimal places.
- Q49: 34.71 to 34.70~34.72 (value 34.71; this only widens what is accepted).
Questions and options
- Q2: added a is not 0; says the sum is over the three pairs of roots.
- Q9(B), (C): "exactly 2".
- Q12, Q13: added "a zero or negative base is allowed wherever the power is a real number". Keys 5 and 6 need it; with a positive base only, the answers would be 3 and 2.
- Q19: (A) printed as "mv^0", now mv^2; asks for the energy just after the thread is taut.
- Q20: water speed is the same everywhere; boat goes outward from the inner to the outer bank.
- Q21: added that the line through B is not the ground. With 100 m as a height above ground, the balls land before they can collide (they would meet about 67 m below it).
- Q22: "anticlockwise (seen from above)".
- Q23: added theta > 45 degrees (needed for a positive m1) and "not to scale".
- Q24: a missing length symbol typed as l; "maximum angle of 60 degrees"; (D) says "point mass".
- Q25(C), (D): "mechanical energy" to "kinetic energy".
- Q26: the enemy's 3V/2 is now relative to the ground (read as relative to the warrior, B was also true); launch speed and 60 degrees are relative to the warrior; same launch and landing height; (D) "horizontal distance".
- Q30, Q31: both balls have speed v0 (the text used v and v0).
- Q32: added "released from rest at the instant shown".
- Q35: "upside down" to "with its apex on top"; added g = 10.
- Q39(A), (B), (D): options now say "decrease".
- Q43: states the molar volume and conditions behind 5.675 vol.
- Q45(A): now "counting terminal atoms also". (C): "oxidation statement" to "oxidation state".
- Q48, Q49: added the bond angle formula, which was missing from the paragraph; Q49 says the equatorial hybrids are s and p only; "OMR" wording changed.
- Asks for two decimal places: Q28, Q29, Q30, Q31, Q34, Q49. Q28 lost the unit "m/s" (it is a ratio).
- Layout only: Q16 (series named S), Q17 (split into N and D), Q10, Q11 (line spacing).
- Grammar, wording or typos only: other stems.
- Original figures from the PDF, unedited: Q19, 20, 21, 22 (stem and four options), 23, 24, 25, 27, 28, 29, 30, 31, 32, 34, 35, 36, 38, 50.

## Teacher should check (P5-2JA)
- Q34: agree with 0.33?
- Q21: agree with the "not the ground" sentence? The other fix is new speeds and a new figure.
- Q12, Q13: happy to allow zero and negative bases? Otherwise change the keys to 3 and 2.
- Q26: agree with the reading of 3V/2? Key C, D depends on it.
- Q24: key B kept. (A) prints (9/4) root(gl/2); the true speed is (9/2) root(gl/2), so (A) is false. If it was meant to be correct, change 9/4 to 9/2 and the key to A,B.
- Q7: key A,C kept. b is shared by both equations, so b < 2; the maximum in (B) and the minimum in (D) are then never attained. Both stay false. The printed solution ignores this.
- Q45: (A) is true only if terminal O atoms count. (D) takes C3O2 as linear (textbook); the gas molecule is slightly bent.
- Q22: key D. A and D differ only in the direction in which the water leaves the pipe, so check that students can see it on a phone.

### P10-1JA
Keys: no stored key changed. All 54 agree after the fixes below.
Questions and options that were wrong
- Q10(B): "IV -> P,S" to "IV -> P,T". S (a^2+b^2+c^2-ab-bc-ca) is not a factor for m=1, n=4, so no option was correct.
- Q44: (P) IF6- REPLACED by IF7. List-II (1) now reads "at least one lone pair, and no lone pair is at an axial position". Options (A), (B) now give P -> 2,3,4. Key B kept. The printed key gave IF6- properties 1,2,4 (it left out dz2, and IF6- has no clear axial positions).
- Q51: "period containing Bridging elements" to "third period" (bridge elements usually means the second period, where no element fits).
- Q52: removed "x 10^-1". The equivalent weight is 82, so as printed x would be 820.
Missing data or clearer wording
- Q20: "identical" wheels that roll without slipping. Q23: the ball is snapped off and all the elastic energy heats the wire.
- Q32, Q35: added g = 10. Q35: upper ends of the wires are fixed.
- Q33: answer to the nearest integer (value 5.04). Q54: nearest integer (value 3.02).
- Q34: distance is measured from P.
- Q42(A): "V has three real roots" to "V can have three real roots".
- Q49: says to take the observed dipole moment as the mole-fraction weighted average.
- Grammar, wording, units or layout only: other stems (for example Q19 "if" to "is", Q37 "GI" written out). Match lists are stacked for phones.
- Original figures from the PDF, unedited (white behind transparency): Q19, 20, 22, 23, 24, 26 (four), 27, 28 (four), 29, 30, 31 (two), 32, 33, 34, 35, 37 (four), 38 (four), 43 (eight), 47, 48 (eight).

## Teacher should check (P10-1JA)
- Q44: agree with IF7 and the new statement (1)? Please check this one first.
- Q10(B), Q51, Q52: agree with the three corrections?
- Q49: key 8 D needs a simple average. Physically mu^2 is averaged, which gives 4 D, and 8 D is not realistic for this molecule. Consider changing the key to 4 and dropping the added sentence.
- Q39: (B) is keyed as a true statement (LUMO of N2+ is pi*), taking the half-filled sigma orbital as the HOMO.
- Q50: key 6 counts NH4SO3F, PCl6-, HNC, HNO3, CO, NO2Cl; S=O bonds are not counted as coordinate.
- Q25(I): the value is 2.15 kJ, matched to 2 kJ (the question says "close approximation").

## Not yet checked
- P11-JM: previewed at 1280 and 390 px in headless Chromium with local KaTeX 0.16.47; submitting the key gave 300/300.
- Previewed in headless Chromium with a local copy of KaTeX (site loads 0.16.9 from cdnjs). Not tried on the live site or a real phone.
- Update CHECKLIST.md after every batch.


## TAPS 2025-26 papers added to the site (30 Dec 2026)
15 papers added; TAPS25-P10-JA is not yet done. Their PDFs were not attached, so TAPS/2025-26/ is not there yet. Ask the teacher before adding them: they contain keys and solutions.
Notes below are copied from each paper's check file.

### TAPS25-P3-1JA

#### Changes made
- Q1: added "α = 30°" (links the text to the figure label), "g = 10 m/s²" and "neglect air resistance"; "initial velocity" -> "initial speed of the shell". g and air resistance were missing.
- Q2: "1 units" -> "1 unit".
- Q3: language: "Position" -> "Positions", "w.r.t." -> "relative to"; added "(in seconds)" after t.
- Q4: language: "dimension of C is" -> "dimensions of C are".
- Q5: "R is the range for horizontal motion" -> projectile launched from the origin over level ground, R the horizontal range (wording made complete).
- Q6: added "V_c < V_b"; "buses plying in either direction" -> "buses leaving each city"; "goes past in T1 second" -> "every T1 seconds".
- Q7: grammar only: "is/are true statement?" -> "statements is/are true?".
- Q8: added "north is taken as positive" (needed for S); "accelerating in south" -> "accelerating towards south".
- Q9: language: "sec" -> "s", "Hondacity" -> "Honda City", added the column heading "Car"; lead-in to the match reworded.
- Q9: added "from rest"; grammar ("have" -> "has", "vechiles" -> "vehicles"); removed the line "Answer the following ... based on the information given in the paragraph".
- Q10: language: first two sentences reworded; meaning unchanged.
- Q10: "column II" -> "List-II".
- Q11: language: "Suggest suitable matches" -> "Choose the suitable matches"; unit definitions joined into one sentence.
- Q12: added "at point P", "the dashed line is the tangent at P" and "n > 0" (the question did not say where the acceleration is wanted).
- Q13: added "g = 10 m/s²" and "neglect air resistance" (both were missing).
- Q14: language: "m/sec" -> "m/s"; "determine the speed v at t. Find 2v" -> "If v is its speed at t, find 2v".
- Q15: stated that the sphere rests on the ground, the particle starts from the ground, α and β are positive integers, and air resistance is neglected.
- Q17: added "in a single plane"; "average relative velocity" -> average magnitude of relative velocity. For random directions in space the answer is 4v/3 and there is no integer n.
- Q18: "q is electron affinity" -> "q is the electron gain enthalpy"; key D (180) -> C (-180). The cycle labels the X → X⁻ step "3q", an enthalpy change, which is -540 kJ. With the old word "affinity", both -180 and 180 could be argued.
- Q19: language: stem reworded slightly.
- Q20: "rest of the quantum numbers are same" -> "rules for the other quantum numbers unchanged"; grammar in option D.
- Q21: language: "statement" -> "statements"; options A and C shortened ("that for process").
- Q22: option C rephrased for readability; meaning unchanged.
- Q23: option A: "because Al-O and O-H bonds can be broken with equal ease" -> "because the Al-O and O-H bonds are equally polar", which is clearly false. The original reason is a common textbook line but is disputed; the printed key C,D treats it as false, so the key is kept.
- Q23: option C: added the electronegativity values and "can be estimated by".
- Q23: option D: stated that the lattice energy meant is that of formation from gaseous ions (sign convention).
- Q23: stem: added "and bonding".
- Q24: language: "lewis" -> "Lewis".
- Q26: layout: List-II placed below List-I so it fits a phone screen.
- Q27: added "compare the four elements given" (the superlatives are only true within this set).
- Q28: layout: List-II placed below List-I so it fits a phone screen. "has the INCORRECT combination" -> "has an INCORRECT combination".
- Q29: statement iii: added "for an outermost electron by Slater's rules".
- Q30: spelling: "accomodated" -> "accommodated".
- Q32: statement labels (A)–(F) relabelled (i)–(vi) so they do not look like options; "less then" -> "less than".
- Q33: language: "process" -> "processes".
- Q34: language: "in negative oxidation state" -> "in a negative oxidation state".
- Q36: language: "From first" -> "From the first".
- Q39: language: "twin prime" -> "twin primes"; "Sum" -> "The sum".
- Q39: grammar: "All natural solutions" -> "All solutions are natural numbers".
- Q42: language: "correct entries" -> "correct entry".
- Q43: language: "x satisfy" -> "x satisfying", "real number" -> "real numbers".
- Q44: language: polynomial sentence reworded.
- Q44: added "for real x ≠ 0"; "Y = sum of value of (a+b+c+d)" -> "Y = a+b+c+d".
- Q45: P: "The value of a is" -> "The positive value of a is" (a has two values, 1 and -1).
- Q45: Q and S: stated that both values of a are used.
- Q47: removed "(are)".
- Q48: "x" -> "the digit x".
- Q49: language: "Value of" -> "The value of".
- Q50: language: "number of students ... are" -> "numbers of students ... are".
- Q50: "exactly mathematics" -> "only mathematics".
- Q51: language: "&" -> "and".

#### Teacher should check
- Q17: confirm the added planar-motion condition.
- Q18: changed key. If your convention is that electron affinity is +180 kJ/mol, restore the old wording and key D, but the figure arrow 3q then reads with the opposite sign.
- Q23: option A was rewritten. My first solve of the original wording gave A,C,D (the usual textbook line); the printed key says C,D. If you teach the original statement as true, restore it and use A,C,D.

### TAPS25-P3-2JA

#### Changes made
- Q2: added "Neglect air resistance." (needed for t = √(t1 t2))
- Q3: stem "The displacement x of a particle at the instant when its velocity is given by v = ..." -> "The velocity of a particle moving along the x-axis, when its displacement is x, is given by v = ..." (grammar)
- Q3: added "The particle is at x = 0 at t = 0" (without it "initial velocity" is undefined)
- Q6: added "Neglect air resistance."
- Q7: added "Neglect air resistance."
- Q8: heading "Question No. 1 to 2" -> "Question No. 8 and 9" (continuous numbering)
- Q9: heading "Question No. 1 to 2" -> "Question No. 8 and 9" (continuous numbering)
- Q10: heading "Question No. 3 to 4" -> "Question No. 10 and 11" (continuous numbering)
- Q11: heading "Question No. 3 to 4" -> "Question No. 10 and 11" (continuous numbering)
- Q11: "altitude of the collision above ground level is" -> added "(in m)"
- Q13: typo "at time t = t" -> "at time t"
- Q15: grammar: "Let the maximum horizontal range, a particle can achieve ... is R" -> "... be R"; "If a particle is projected with speed u, has" -> "... has"
- Q15: key 5 -> 10 : the difference R/5 equals 2R/n only for n = 10. Added "Neglect air resistance."
- Q17: added "sin 37° = 3/5"
- Q17: added "g = 10 m/s²" (missing; 9.8 would give a = 4.9)
- Q19: (C) "All 3d transition metals are paramagnetic" -> "All isolated gaseous atoms of the 3d transition metals (Sc to Cu) are paramagnetic" (Cu metal and Zn are diamagnetic, so the old wording was a second incorrect statement)
- Q20: "answer the questions given below" -> "answer the question given below"
- Q22: (A) added "in a single Lewis (canonical) structure of" (in the resonance hybrid all three O carry the same charge)
- Q24: (A) "IE2 of Cr+ < IE2 of Mn+" -> "IE3 of Cr < IE3 of Mn" (same quantity as the literal wording; the old form could be read as the second ionisation energy of Cr and Mn, which makes it false)
- Q25: heading "Question No. 1 to 2" -> "Question No. 25 and 26" (continuous numbering)
- Q26: heading "Question No. 1 to 2" -> "Question No. 25 and 26" (continuous numbering)
- Q27: heading "Question No. 3 to 4" -> "Question No. 27 and 28" (continuous numbering)
- Q27: added the radius basis to (i) and "magnitude of" to (iii) (both depend on convention)
- Q28: heading "Question No. 3 to 4" -> "Question No. 27 and 28" (continuous numbering)
- Q28: "ionisation energy" -> "first ionisation energy"
- Q30: table row III: "(aq)" after each ion -> "(all aq)" once, "Cs+1" -> "Cs+" (fits phone width)
- Q30: "P and Q are correct and incorrect orders" -> "P and Q are the numbers of correct and incorrect orders"
- Q32: added that the hydration energies are per mole of the ion
- Q33: unreadable symbol in "AlF3" typed as Al
- Q34: list value 930 -> 630 (RbI is 630; 930 matches no alkali fluoride or iodide; answer unaffected)
- Q37: added α ≠ β (for α = β the value would be 2)
- Q40: added n ≠ p (if n = p option (A) would be a correct statement)
- Q42: heading "Question No. 1 to 2" -> "Question No. 42 and 43" (continuous numbering)
- Q43: heading "Question No. 1 to 2" -> "Question No. 42 and 43" (continuous numbering)
- Q44: heading "Question No. 3 to 4" -> "Question No. 44 and 45" (continuous numbering)
- Q45: heading "Question No. 3 to 4" -> "Question No. 44 and 45" (continuous numbering)

#### Teacher should check
- Q2: Confirm the added assumption "Neglect air resistance."
- Q3: Confirm the added assumption x = 0 at t = 0.
- Q6: Confirm the added assumption "Neglect air resistance."
- Q7: Confirm the added assumption "Neglect air resistance."
- Q15: Key changed from 5 to 10. (5 would need the difference between the two 3R/5 trajectories, 2R/5, which is not what the question asks.)
- Q17: Confirm the added g = 10 m/s² and sin 37° = 3/5.
- Q19: Confirm the rewording of option (C).
- Q22: Option (A) depends on this wording.
- Q24: Confirm that (A) meant the third ionisation energy.
- Q26: Statement (vi) is counted false: the S–O bond order in SO3 is not greater than in SO2.
- Q27: Confirm the radius convention in (i) and the magnitude reading in (iii).
- Q29: Answer relies on long-form (1 to 18) group numbers, as the question states. With old Roman-numeral groups it would be 0.
- Q32: Confirm that the ratio uses hydration energy per mole of each ion (answer 60).
- Q37: Confirm the added condition α ≠ β.
- Q40: Confirm the added condition n ≠ p.

### TAPS25-P4-JA

#### Changes made
- Q1: added "Neglect air resistance and take g = 10 m/s^2"; option C needs g
- Q1: "Let they collide" -> "Let them collide"; "same/different speed" grammar
- Q2: "5 km/hr" -> "5 km/hr relative to the water"; "w.r.t. the river" -> "with respect to the river flow"
- Q3: grammar: "it appear" -> "it appears"
- Q3: added "from rest"; "still falling" -> "again falling", to match option D
- Q4: added that the slant face of the support is perpendicular to the wedge face; without it the forces are not fixed by alpha
- Q5: grammar in the spring description ("tied with" -> "tied to")
- Q5: added "smooth horizontal floor"; "larger part" -> "longer part"; the unreadable length symbol is typed as l0
- Q6: added g = 10 m/s^2, light strings, frictionless pulleys
- Q6: option A 5.86 -> "about 5.87" (88/15 = 5.867)
- Q6: option C "about 41.4" -> "about 41.3" N (124/3)
- Q6: option B "17.7 N" -> "about 17.7 N"
- Q7: added "all surfaces smooth, bar moves only vertically"; shared text reworded
- Q8: option C g/(tan θ + (M/m) cot θ) -> g/(1 + (M/m) cot^2 θ); the printed option is the acceleration of M, so no option was correct
- Q8: added "all surfaces smooth, bar moves only vertically"; shared text reworded
- Q9: added "light" string and "static and kinetic" coefficient; fixed "horiozntal" and "tension the string"
- Q10: added "light" string and "static and kinetic" coefficient; fixed "horiozntal" and "tension the string"
- Q11: noted that the arrow labelled S in the figure is gravity
- Q12: removed "b is large enough that the particle never touches the bottom plate" from this question (it contradicted the question) and reworded it to "b fixed, h such that the particle hits the lower plate"
- Q13: "two momentum" -> "two momentum vectors"; added unit and the small-angle approximation (exact value 1.99)
- Q15: added smooth floor and g = 10 m/s^2 (needed for a unique answer)
- Q16: "10x, find x" -> "10n, find n"; x already names a coordinate
- Q17: "long ball" -> "long hall"; added g = 10, sin 37 = 0.6 and the unit metre
- Q18: added "both axes to the same scale"
- Q19: grammar: "elevan" -> "eleven", "p-subshell" -> "p-subshells", "having largest size than" -> "larger than"
- Q20: "pair" -> "pair(s)"
- Q22: punctuation; HF state symbol (unreadable glyph) typed as HF(l)
- Q25: grammar in the shared text
- Q26: "for given reaction" -> "for the reaction"
- Q26: grammar in the shared text
- Q27: grammar: "4 quantum number" -> "four quantum numbers"
- Q28: grammar: "4 quantum number" -> "four quantum numbers"
- Q29: shared text grammar ("arround" -> "around")
- Q29: added "(between adjacent bonds)", since the axial F-Cl-F angle is about 175 degrees
- Q30: "shape of ... are" -> "shapes of ... are"
- Q30: shared text grammar ("arround" -> "around")
- Q31: added "cyclic"; grammar
- Q33: "number of group" -> "group number"
- Q34: reworded "3 atoms in a plane and carbon must be in that plane"
- Q36: (iv) "bonds which are at 180" -> "F-S-F bond angles equal to 180"; added "A leading zero may be omitted"
- Q37: capitalisation and full stops in options
- Q38: added "positive"
- Q39: grammar: "roots of equation ... are" -> "Let the roots ... be"
- Q39: "12a2" -> "18a2"; with 12a2 there is no natural b
- Q39: removed the stray "a, b are relatively prime" (no a is defined)
- Q41: grammar in options A, B, D
- Q42: "integral value of k can be" -> "an integral value of k can be"
- Q44: key A -> C (-23/12)
- Q45: "has 2 distinct negative roots can be equal to" -> "a value of k for which it has exactly 2 distinct negative roots"
- Q46: "has three real and distinct solutions" -> "exactly three distinct real solutions"
- Q47: "Value of sum of first term and second term" -> "The sum of the first and second terms"
- Q48: added "the" before "minimum" and "maximum"
- Q51: grammar: "lies" -> "lie"

#### Teacher should check
- Q4: the perpendicular support face was inferred from the figure (drawn at about 90 degrees) and the printed solution
- Q8: option C was replaced (key letter unchanged)
- Q12: question stem reworded; key unchanged
- Q18: the sketch is not to scale (its tangent does not meet the axis where a true parabola would); the text fixes the answer
- Q25: the key is "None of these"; A to C are all clearly false, so it was kept. If you do not want such keys, change B to "IE3 of M1 and M2 respectively" and the key to B
- Q39: coefficient in the data was changed; key unchanged
- Q44: printed key A is wrong; key changed to C

### TAPS25-P4-JM

#### Changes made
- Q1: "incline plane" -> "inclined plane"; "velocity of ball" -> "velocity of the ball"; punctuation.
- Q2: Opening "As shown velocity and acceleration of both block" -> "The velocities and accelerations of two blocks are as shown".
- Q2: "find minimum separation of each block" -> "find the minimum separation (in m) between the blocks"; original wording was meaningless and had no unit.
- Q3: "with horizontal as shown" -> "with the horizontal is alpha = 30 deg, as shown"; "its initial velocity" -> "initial velocity of the shell".
- Q3: "g = 10 m/s^2" and "(alpha = 30 deg)" added; g was missing and the figure labels the angle alpha.
- Q4: "the man if he wants to cross" -> "A man starting from A wants to cross"; "will be" reordered.
- Q4: Stem clarified: "river flow varies with perpendicular distance from point A" -> "speed of river flow varies with perpendicular distance y from the bank at point A"; vm stated as speed relative to water.
- Q5: "as shown in figure" -> "as shown in the figure".
- Q6: "crosses the river" -> "crosses a river".
- Q8: "the fixed smooth wedge" -> "a fixed smooth wedge"; "is acting" -> "acts"; "Now theta is changing ... then graph" -> "If theta changes ..., the graph".
- Q9: Two-column table typed as List-I stacked above List-II; final full stop dropped from item (4).
- Q10: "The floor is smooth" added (needed for a unique answer); "mid-point of string" -> "mid-point of the rope".
- Q11: "Net force involved in a closed system" -> "Net internal force in a closed system"; "Newtons" -> "Newton".
- Q12: "in first second" -> "in the first second".
- Q12: Option (B) cos^-1(sin 3pi/10) -> cos^-1(cos 3pi/10); printed (A) and (B) were both equal to pi/5.
- Q13: "in the fig." -> "in the figure".
- Q14: "meters" -> "metres"; "the velocity" -> "its velocity"; "Then acceleration" -> "The acceleration".
- Q15: "in parabolic path" -> "in a parabolic path"; "Acceleration in a body" -> "of a body"; capitalisation in option (D).
- Q16: "A particles" -> "A particle"; "with time t" -> "as a function of time t"; "m/s" shown after sqrt(v).
- Q16: "Then v (in m/s) is" -> "Then v is"; the speed is sqrt(v) m/s, so v is not itself in m/s.
- Q17: "car was run" -> "the car was run"; last sentence reordered slightly.
- Q17: "the maximum mileage" -> "the maximum mileage (approximately)"; exact value is 17.07 km/L.
- Q18: "Javelin" -> "javelin".
- Q18: Spelling "athelete" -> "athlete".
- Q19: "sailing towards north-east with velocity" -> "sailing with velocity"; 30i + 50j is not north-east.
- Q20: "rope deviated at an angle" -> "rope deviates by an angle".
- Q21: "on the corner" -> "in the corner".
- Q21: "smooth" added for the inclined planes; needed for a unique answer.
- Q22: "with speed of" -> "with a speed of".
- Q22: "(in m/s)" added.
- Q23: "variation with time (t), in velocity (v)" -> "variation with time (t) of the velocity (v)".
- Q24: "the incline plane" -> "an inclined plane"; "angle of incline plane is given" -> "angle of the inclined plane is".
- Q24: "g = 10 m/s^2" added; it was missing.
- Q25: "observer on ground" -> "observer on the ground".
- Q26: "is correct explanation" -> "is the correct explanation".
- Q28: "dipole moment in molecule" -> "in a molecule"; "of carbon family" -> "of the carbon family".
- Q29: Column headings "A", "B" -> "Column A", "Column B".
- Q29: "Dipole - dipole" -> "Dipole - dipole (stationary dipoles)"; rotating dipoles go as 1/r^6.
- Q30: Subscripts typed uniformly as C-H; the four labelled quantities placed on separate lines.
- Q30: "as predicted by Bent's rule" added to the stem; measured C-H lengths are nearly equal and do not show this trend clearly.
- Q31: "In which of the following both are nonpolar" -> "In which of the following are both species nonpolar".
- Q36: "Formal charge (F.C) on three oxygen atoms" -> "formal charge on the three oxygen atoms".
- Q37: "number of lone pair ... are same" -> "are the number of lone pairs ... the same".
- Q38: "has highest value" -> "has the highest value".
- Q39: Grammar: "Which of the following option contain all oxide are amphoteric" -> "In which of the following options are all the oxides amphoteric".
- Q40: "Which of the following reaction is" -> "reactions is".
- Q41: "is not deciding factor" -> "is NOT the deciding factor".
- Q42: "into given" -> "into the given"; "upcoming electron" -> "incoming electron"; "Accomodation" -> "Accommodation".
- Q42: Missing-glyph box restored as the letter l (script ell) in option (C).
- Q43: "number of electron" -> "number of electrons".
- Q43: Missing-glyph boxes restored as script ell in all four options.
- Q44: Removed the preamble "These questions contains ..."; "same hybridise central atom" -> "the same hybridisation of the central atom".
- Q45: "Match the following questions" -> "Match the following"; table typed as List-I stacked above List-II.
- Q46: "Find total number of maximum orbitals" -> "Find the maximum number of orbitals".
- Q48: "have hydrogen bonding" -> "show hydrogen bonding among their own molecules or ions"; formate can otherwise accept H-bonds from another donor.
- Q49: Stem "Which of the following is / are incorrectly matched" -> "How many of the following are incorrectly matched" (numerical answer).
- Q49: (iii) Li+ -> Na+. With Li+ the order is true for Shannon radii (76 > 72 pm) but false for Pauling radii (60 lt 65 pm); Na+ is true for both.
- Q49: Missing-glyph boxes in (iv) restored as Al and Tl.
- Q50: "find out number" -> "find the number".
- Q50: Added "(Treat H2S as unhybridised, by Drago's rule.)"; without it the count could be 4 or 5.
- Q51: "p and q are solutions" -> "p and q be the solutions"; log written as (log5 x)^2 for clarity.
- Q52: Punctuation: comma and full stop around the first sentence.
- Q53: Reason-R "added to three consecutive positive terms" -> "added to each of three consecutive positive terms".
- Q54: "If" added at the start.
- Q57: "Let square root of, ... is" -> "Let the square root of ... be".
- Q58: "are in A.P./G.P." -> "be in A.P./G.P."; "and let h be the H.M.".
- Q59: Item texts lightly reworded ("then value of" -> "the value of"; "a & b are coprime numbers" -> "a, b coprime").
- Q59: List-I labels (A)-(D) relabelled (P)-(S), in the table and options, to avoid a clash with the option letters.
- Q61: "(of radius R)" added.
- Q62: "are inserted" -> "be inserted".
- Q64: "roots of equation" -> "roots of the equation"; "&" -> "and".
- Q65: "Atleast" -> "At least"; "&" -> "and".
- Q65: "Let (...) = 0 (...) has real solutions" -> "Let the equation ... have real solutions".
- Q66: "be sum of n terms" -> "be the sum of n terms".
- Q67: Comma before "then" -> new sentence.
- Q70: "Complete solution set" -> "The complete solution set".
- Q72: Stem reworded: "number of integral values of x in the inequality ... holds true is number PQRS" -> "for which the inequality holds is the four-digit number PQRS".
- Q73: "Let ... upto n terms is equal to 1575" -> "If the sum of n terms of ... is equal to 1575".
- Q75: "alpha, beta be the roots" -> "are the roots"; "then number" -> "then the number".

#### Teacher should check
- Q3: The exact maximum under the roof is 39.6 m (at 41.2 deg), not 40 m (45 deg would hit the roof). Key B kept because the question says "approximate". No printed solution is given.
- Q10: Assumption added: smooth floor. Confirm.
- Q12: Option (B) was replaced because it duplicated option (A). Key unchanged.
- Q21: Assumption added: smooth inclined planes. Confirm.
- Q24: Assumption added: g = 10 m/s^2. Confirm.
- Q29: Assumption added: stationary dipoles (1/r^3). Confirm.
- Q30: The order is the theoretical (Bent's rule) one; experimental C-H lengths in the fluoromethanes differ very little.
- Q48: Convention: formate ion is not counted because it cannot hydrogen-bond among its own ions. Confirm.
- Q49: Item (iii) was altered (Li+ to Na+) to remove the Li+/Mg2+ radius ambiguity. Item (viii) is taken as correct (the usual textbook size-ratio order); please confirm.
- Q50: The added Drago's-rule note fixes the answer at the printed 4. No printed solution is given.

### TAPS25-P5-1JA

#### Changes made
- Q4: "Take g = 10 m/s^2" added (with g = 9.8 the value is 0.196).
- Q6: "Take g = 10 m/s^2" added.
- Q8: Options: "5" removed from P in all four options (A, C: P → 1,2,5 -> 1,2; B, D: P → 2,5 -> 2). In P the string tension supplies the centripetal force, so no printed option was fully correct.
- Q8: "(Neglect air resistance.)" added; otherwise the car in R could need a y-component of friction.
- Q9: Options A and C: P → 3 changed to P → 2,3 (when u is along F the speed increases, so 2 also applies to P).
- Q9: "(non-zero)" added after initial velocity.
- Q10: Note added defining θ, the arrows and "friction upward".
- Q11: "Take g = 10 m/s^2" added.
- Q13: "Take g = 10 m/s^2" added.
- Q15: "then fill L/40" -> "then find L/40".
- Q16: "(positive)" and the note on the tangent and tan 37° = 3/4 added.
- Q24: Stem: "Choose the option in which every pairing is correct (...)" added, because option B lists only one of several matches per entry.
- Q27: "(initially pure)" and "(Answer up to two decimal places.)" added; accepted answer 33.33 -> 33.3~33.34.
- Q28: Accepted answer 4.80 -> 4.8~4.81, to allow either value of the electron charge.
- Q29: "Phlogophite" -> "Phlogopite". "Al" (the l is an unprinted glyph box on the page) typed in both places.
- Q30: "(a single bridging O atom; peroxy links not counted)" added.
- Q31: "Xonolite" -> "Xonotlite".
- Q35: "has two real solutions" -> "has exactly two distinct real solutions".
- Q41: R: "is can be" -> "can be".
- Q42: "is" added at the end of P and S.

#### Teacher should check
- Q4: Value of g added.
- Q6: Value of g added.
- Q8: All four options edited (P entry). Printed key B kept.
- Q9: Options A and C edited. Printed key C kept.
- Q11: Value of g added.
- Q13: Value of g added.
- Q30: Convention: P4O8 counted through its two P(V) tetrahedra; H2S2O8 excluded as a peroxy link.
- Q35: Wording tightened.

### TAPS25-P5-2JA

#### Changes made
- Q1: punctuation only: comma before "where K", closing ":-" removed.
- Q2: units style: "rad/sec" -> "rad/s", "m/sec^2" -> "m/s^2".
- Q2: added "smooth" before "hemispherical bowl"; with friction a whole range of angular speeds gives equilibrium.
- Q3: added "The pulleys and strings are ideal (massless, frictionless)." (not stated, needed for a unique result).
- Q5: "(Take g = 10 m/s^2)" moved from option (D) into the stem; "to wall" -> "to the wall".
- Q5: (D) "to slide C towards left, F should be at least 50 N" -> "the minimum value of F needed to slide C towards left is 50 N". As printed it can be read as true, because F must be at least 80 N and therefore also at least 50 N.
- Q6: grammar only: articles added in options (B) and (C).
- Q6: grammar only: "which is passing through ... pulley shown in figure" -> "which passes through ... pulley as shown in figure".
- Q7: grammar only: "at angle 45°" -> "at an angle 45°"; "it appear to him" -> "it appears to him".
- Q8: grammar only: "in opposite direction of" -> "in the direction opposite to".
- Q8: "after 4 s it was dropped" -> "4 s after it is thrown onto the belt".
- Q9: grammar only: "If velocity ... are taken ... Then fill the (x+y+z)" -> "Velocity ... are taken ... Find (x+y+z)".
- Q10: stem rewritten for grammar; "sqrt(agh/b)" -> "sqrt(agH/b)" to match H in the figure; added "a and b are coprime positive integers" (otherwise a+b is not unique).
- Q11: typography only: "&" -> "and".
- Q12: grammar only: "when the finished" -> "when he finished"; missing articles added.
- Q12: added "frictionless" before "bowl shaped track" and "Take g = 10 m/s^2" (without g the value is not unique); "in a circular the path" -> "in a circular path"; "height y of an hovercraft" -> "height y (in m) of a hovercraft".
- Q13: typed the missing length symbol (it prints as a blank box) as ℓ; added the article in "a horizontal plane on a frictionless surface".
- Q14: stem "In figure shown, frictional force acting on block A is" -> "In the figure shown, ... Find the frictional force (in N) acting on block A".
- Q14: added "The string is just taut with zero tension at first, and the force on B is increased gradually from zero to 9 N. Take g = 10 m/s^2." Without the history any value from 3 N to 3.1 N is consistent; with g = 9.8 the blocks would move.
- Q15: grammar only: "just after releasing" -> "just after release"; "natural length of 2m" sentence tidied.
- Q15: added "Take g = 10 m/s^2"; "k^0" -> "k0" (misprint); "Both spring have" -> "Both springs have".
- Q16: "to the end of" -> "to the ends of"; "Find the acceleration" -> "Find the magnitude of the acceleration".
- Q16: added "All surfaces are smooth", "(in m/s^2)" and "Take g = 10 m/s^2" (a number is asked for).
- Q17: grammar only: "satisfy" -> "satisfies"; "oxide" -> "oxides"; "Element has largest" -> "Element with the largest"; "Element forms" -> "Element that forms".
- Q17: option (B) "UXYW" -> "UXVW". The printed option needs Kr to be larger than Na, which holds only when Kr's van der Waals radius is compared with Na's metallic radius.
- Q18: "is/are correctly matched" -> "is correctly matched" (single-correct section); "atleast" -> "at least".
- Q19: the two column headings and lists are typed as a table; "Set of condition" -> "Set of conditions".
- Q19: option (D) "None of these" -> "(III) = p, r" (a "none of these" answer replaced by a real one).
- Q20: "number of mole" -> "number of moles".
- Q21: grammar only: articles added in the options.
- Q21: "The CORRECT statement ... is" -> "The CORRECT statement(s) ... is/are".
- Q22: "orders is incorrect" -> "order(s) is/are incorrect"; "per tetrahedral" -> "per tetrahedron".
- Q23: "&" -> "and".
- Q24: grammar only: "zero nodal plane" -> "zero nodal planes"; "are same" -> "are the same".
- Q24: "statement is/are" -> "statement(s) is/are".
- Q25: grammar only: "If electron are filled in element" -> "Suppose electrons are filled in elements"; "completes" -> "is completed".
- Q26: "large than" -> "is larger than"; "(iv) Ga > Tl (size)" -> "(iv) Ga, Tl (size)" (the stray > asserted a comparison); added the meanings of IE2, EA and HE.
- Q27: added "(in degrees)".
- Q28: "6 membered ring is/are" -> "6-membered ring(s) is/are".
- Q29: "species in which are planar" -> "species which are planar"; the formulas, pictures in the source, are typed.
- Q30: "x.y" -> "x × y" (the dot could be read as a decimal point, 6.3).
- Q31: added atomic masses and "(up to two decimal places)"; key "46.67" -> range 46.66~46.67 to allow truncation.
- Q32: "How many gram ... contain 40 g oxygen in gm ?" -> "How many grams ... contain 40 g of oxygen?"; key "86.50" -> range 86.5~86.6 (exact value 86.5625, so 86.56 must be accepted).
- Q33: grammar only: "then value of" -> "then the value of".
- Q35: option (C) "non-positive" -> "zero" (a negative number is also non-positive, so B and C were both true); "Let a, b, c are" -> "Let a, b, c be".
- Q36: added "where a ≠ 0" (for a = 0 one root is 0, so no option holds); "Let α and β are" -> "Let α and β be".
- Q37: grammar only: "Consider an equation ... then" -> "Consider the equation ... Then".
- Q38: "compelx" -> "complex".
- Q39: "Let ... are" -> "Let ... be".
- Q40: "let a1 is" -> "if a1 is"; "let the common difference ... is" -> "if the common difference ... is"; added "(k ∈ N)" in (D).
- Q41: "such the" -> "such that".
- Q42: grammar only: "Given sequence" -> "Given a sequence".
- Q43: grammar only: "x, y, z are in A.P." -> "x, y, z be in A.P.".
- Q44: "a, b, c, > 0" -> "a, b, c > 0"; key "2.82" -> range 2.82~2.83 (2 sqrt2 = 2.828).
- Q45: added "The value of" before the expression.
- Q46: "no. of integers" -> "the number of integers".
- Q47: grammar only: added "is" at the end of the stem.
- Q48: added "(up to two decimal places)"; key "2.83" -> range 2.82~2.83 to allow truncation.

#### Teacher should check
- Q5: Option D was reworded so that it is clearly false. Confirm.
- Q14: Added initial condition and g to remove static indeterminacy. Confirm.
- Q17: Option B replaced; the printed solution argues for Y = Kr. Key letter unchanged.
- Q18: The printed solution says 5 species have a 180 degree angle; we count 4. Option B is false either way.
- Q19: Option D replaced. Key letter unchanged.
- Q22: B relies on the usual convention: strength of one hydrogen bond, not its total extent.
- Q26: Confirm the intended form of pair (iv).
- Q29: The answer treats p-chlorotoluene as non-planar (methyl hydrogens). Counting it planar would give 3.
- Q32: Key widened to a range.
- Q35: Option C replaced.
- Q36: Condition a ≠ 0 added.
- Q46: Assumes (x-3)^1 is accepted for negative x-3 (the exponent equals 1 on the whole domain). A "base must be positive" convention would leave no solutions.

### TAPS25-P6-JA

#### Changes made
- Q1: Grammar: "of train" -> "of the train".
- Q1: "moving with constant velocity" -> "moving with constant velocity $v_0$". Without a symbol for the train speed, D ("data insufficient") could be argued true for the boy's measurement.
- Q1: Key A,C -> A,C,D.
- Q3: Added "The string is light, the pulley is ideal"; needed for a = 2g/7.
- Q4: Grammar: "motion A and B" -> "motion of A and B".
- Q5: Spelling "center" -> "centre"; comma added in (B).
- Q7: Wording: "T is tension in string & match with List-II" -> "... Match List-I with List-II".
- Q8: Grammar: "two circular cavity" -> "two circular cavities".
- Q8: Added "All bodies are uniform, of the same material and thickness"; needed for IV.
- Q10: Wording: "Direction of velocity vectors" -> "The directions of the velocity vectors".
- Q10: Added "Only the directions of the velocities are known, not their magnitudes" (II and IV have several possibilities for that reason).
- Q10: List-I (IV) "Direction of velocity of air" -> "Possible direction of velocity of air".
- Q11: Grammar: "any frictions" -> "any friction"; "If frame is given" -> "The frame is then given".
- Q11: Added "(in m/s)".
- Q12: Grammar: "starts from initial angular velocity ... . Such that" -> "starts with initial angular velocity ..., such that"; "from its velocity" -> "with its velocity".
- Q12: Added units "rad/s" and "m/s".
- Q13: Wording: "at the moment when" joined to "θ = 45°" (misplaced in the PDF).
- Q14: Added "(x in metre)".
- Q14: "at rest at x = 1" -> "at rest at $x=\sqrt5\,$m". From x = 1 the particle moves towards negative x and can never reach x = 3.
- Q14: "Its velocity at x = 3 can be" -> "Its speed (in m/s) at x = 3 m is" (one value, not plus or minus).
- Q15: Grammar: "shown in figure" -> "shown in the figure".
- Q15: Added "The rope is light, the pulleys are ideal and the man does not move relative to the board".
- Q16: "with deceleration" -> "with uniform deceleration".
- Q17: "fill the value of ‘n’ in" -> "find the value of n".
- Q18: Added "of radius R resting on the ground" and "from the ground"; both were only in the figure or implied.
- Q19: Units "ml" -> "mL".
- Q19: Added "and the water formed condenses"; with water vapour the volume would not contract.
- Q20: (B) 8.69 g -> 8.70 g and (C) 45.55% -> 45.56% (correct rounding).
- Q22: Added "each dot is a carbon atom carrying enough H atoms to complete its valency".
- Q23: "statement is/are" -> "statement(s) is/are".
- Q24: "statement is" -> "statement(s) is/are"; "accept electron" -> "accept an electron".
- Q25: Units "gm" -> "g"; "is only correct" -> "is the only correct".
- Q26: Grammar: "gases mixture" -> "gas mixture".
- Q26: Added "(at constant temperature and pressure)"; x is otherwise undefined.
- Q27: Grammar: "Contain" -> "Contains" in List-II.
- Q27: "Anhydrous sulphuric acid (cyclic allotrope)" -> "Sulphur trioxide, the anhydride of sulphuric acid (cyclic trimer)"; SO3 is a compound, not an allotrope.
- Q28: "principle quantum number" -> "principal quantum number"; "configuration have" -> "configuration has".
- Q29: Grammar: "liter" -> "litre", "condition" -> "conditions".
- Q30: Grammar: "All the volume are" -> "All the volumes are".
- Q30: Grammar: "is mixture with" -> "is mixed with", "are passes" -> "are passed".
- Q31: Grammar: "must be diluted" -> "that must be diluted".
- Q32: Added "decomposes completely", defined STP as 273 K and 1 bar (molar volume 22.7 L); "looses" -> "liberates".
- Q34: Added "(the two open bond ends are CH3 groups)"; the right-hand one stops close to the acid oxygen and could be read as closing a ring.
- Q35: Grammar: "central atom" -> "central atoms", "P exhibit" -> "P exhibits", "lone pair" -> "lone pairs".
- Q35: "Q, P, T exhibit covalency of one" -> "Q, R, T exhibit covalency of one" (P already has covalency two).
- Q35: "uniformely" -> "uniformly".
- Q36: Spelling: "Van der waal's" -> "Van der Waals", "intractions" -> "interactions".
- Q43: Removed a stray comma before "is" in List-I (IV).
- Q44: (III) typed as log base (x+1) of (√2 x); reading it as √(2x) gives the same answer, 2.
- Q45: List-I (II) "2e^{2x} - 5e^x + 4 = 0" -> "2e^{2x} - 6e^x + 4 = 0". The printed equation has discriminant -7, so no real solutions.
- Q47: "is define as" -> "is defined as".
- Q52: Grammar: "equations ... has" -> "equation ... has".

#### Teacher should check
- Q1: Changed key. The printed solution only argues that the two displacements differ and does not address D.
- Q14: Question data changed (starting point). The key 4 is unchanged; the printed solution integrates from 1 to 3 without noticing that the motion is impossible.
- Q22: The dotted hexagon is unusual notation; it is read as cyclohexane, as the printed solution does.
- Q32: STP = 1 bar (22.7 L/mol) is assumed. With 22.4 L/mol the data do not give a clean answer.
- Q33: Uses the school convention that an aromatic CH carbon counts as secondary.
- Q34: The anhydride is counted as one functional group.
- Q45: Equation changed. The printed solution uses the product of roots (2) of an equation with no real roots; the key is unchanged.

### TAPS25-P6-JM

#### Changes made
- Q1: Wording: "in figure" -> "in the figure".
- Q1: "Take g = 10 m/s²" added.
- Q2: Wording: "100N force is applied on block A & B" -> "a 100 N force is applied on each of the blocks A and B"; "&" -> "and"; "by amount 10 cm / 30 cm" -> "by 10 cm / 30 cm".
- Q2: Note added that K = 400 N/m (figure prints 100 N/m, which violates energy conservation with the other data). Figure not edited. Answer unaffected.
- Q3: Degree signs added to the angle range.
- Q4: Wording: "at a angle" -> "at an angle"; "Radius of curvature ... at its highest point of trajectory" -> "The radius of curvature ... at the highest point of its trajectory".
- Q5: Wording: "Breaking strength of both the strings" -> "The breaking strength of each string"; "by which system" -> "with which the system"; "rad/sec" -> "rad/s".
- Q5: "a string" -> "strings".
- Q6: "starting from rest" added.
- Q7: g = 10 m/s² added.
- Q8: Typos: "a projectors" -> "a projector", "the velocity" capitalised.
- Q9: Wording: Instruction "match List-I with List-II" added.
- Q9: g = 10 m/s² added. List-I stacked above List-II for phone width.
- Q10: Wording: Missing articles added ("above the ground").
- Q11: Wording: "given initial speed" -> "given an initial speed".
- Q11: Option D reworded: "Final speed ... is towards right" -> "Final velocity ... is towards the right".
- Q12: Stem reworded for clear English; meaning unchanged.
- Q13: Wording: "which one is observed by Santa and other by Banta" -> "one observed by Santa and the other by Banta"; "&" -> "and".
- Q14: Wording: "Instantaneous velocity" -> "is the instantaneous velocity".
- Q15: Wording: "is Rate of change" -> "is the rate of change"; full stop added.
- Q16: Wording: "The minimum value of speed of projection ... ?" -> "What is the minimum speed of projection ... ?"; unit m written in P(24 m, 7 m).
- Q16: g = 10 m/s² added.
- Q17: Wording: "directed towards downward" -> "directed downward".
- Q18: Typos fixed ("He" -> "he", "to rain" -> "from the rain").
- Q19: Wording: "radius vectors are equal to" -> "radius vectors are".
- Q20: Exponent e^{mv²/2kT} -> e^{-mv²/2kT}; "f(v) is taken as dimensionless" added (a true probability density would make no option correct).
- Q21: Wording: Articles added; "i.e." removed.
- Q23: Wording: "at any arbitrary x = a coordinate" -> "at any arbitrary coordinate x = a".
- Q25: Wording: "The following figure" -> "The figure"; "Disc has" -> "The disc has"; "With respect to origin as centre of larger disc" -> "With the centre of the larger disc as origin".
- Q26: Wording: "Salt and water is formed" -> "are formed".
- Q26: "assume SrSO4 stays completely dissolved" added. List-I stacked above List-II for phone width.
- Q27: Wording: "lesser than pure water" -> "lesser than that of pure water"; "gm/ml" -> "g/mL".
- Q27: "As" removed from the start of Statement-2.
- Q28: Wording: "When you will calculate" -> "When you calculate".
- Q29: Wording: "The pressure exerted ... is finally" -> "The final pressure exerted ... is"; lost liquid-state symbol restored as (l).
- Q29: Added: neglect vapour pressure of water and solubility of O2.
- Q30: Wording: "gm" -> "g".
- Q30: Atomic masses Fe = 56, O = 16 added.
- Q31: Added: volumes at same temperature and pressure, water condensed.
- Q32: Wording: "ml" -> "mL"; "KOH solvent" -> "KOH solution".
- Q33: Atomic masses Mg = 24, I = 127 added.
- Q34: Wording: "gram"/"gm" -> "g".
- Q34: C = 12, O = 16 added.
- Q35: Wording: "ml" -> "mL"; "400 litre" -> "400 L"; "gm" -> "g".
- Q35: Atomic masses added.
- Q36: Label "Assertion (R)" -> "Reason (R)".
- Q37: "at their normal boiling points" added to B; "acidic nature" -> "first acid dissociation constant" in D.
- Q38: Wording: "functional group is" -> "functional groups is".
- Q40: Wording: "following statement is" -> "following statements is".
- Q41: Wording: "order is" -> "orders is".
- Q42: Wording: "order is" -> "orders is".
- Q43: Wording: "match(s)?" -> "match." (single answer).
- Q43: Row labels (a)-(d) -> (i)-(iv) to avoid clash with option letters.
- Q44: Wording: "order sequence(s)" -> "order." (single answer).
- Q45: Wording: "Number of statements which are correct" -> "Find the number of statements which are correct"; "phosphorous" -> "phosphorus"; "Hybridization" -> "Hybridisation"; "than diamond" -> "than in diamond"; articles added.
- Q45: Statement labels (a)-(e) -> (i)-(v) to avoid clash with option letters.
- Q47: Wording: "Molecular formula of compound is ... if" -> "The molecular formula of a compound is ... . If"; (x + y) -> (X + Y) to match the formula.
- Q48: Wording: "Double bond equivalent of the following compound is" -> "Find the double bond equivalent of the following compound".
- Q49: Wording: "nomenclature:" -> "nomenclature?".
- Q51: Wording: "denotes" -> "denote".
- Q52: Wording: "If k be" -> "If k is".
- Q55: "of the" -> "of the equation".
- Q58: Wording: "then value of" -> "then the value of".
- Q59: Wording: "code given below the list" -> "below the lists".
- Q59: List-I labels (A)-(D) -> (i)-(iv) and List-II (I)-(IV) -> (1)-(4) to avoid clashes; "x real" stated in (iii); lists stacked for phone width.
- Q63: Wording: "If k be the value" -> "and k is the value".
- Q64: Wording: "number of integral solutions are" -> "is".
- Q65: Wording: "is quadratic equation" -> "is a quadratic equation"; "lying in (a, b)" -> "lying between a and b".
- Q66: Wording: "Let x be ... then x is equal to" -> "Let x = ... . Then x is equal to".
- Q67: Wording: "lf" -> "If".
- Q68: "inequalities" -> "inequality".
- Q69: Wording: "all polynomial ... are" -> "all non-constant polynomials ... is".
- Q69: "non-constant" added.
- Q70: Wording: "then value of" -> "then the value of".
- Q70: Option C: open right end -> closed, (1/2, (1+√2)/√2) -> (1/2, (1+√2)/√2]. As printed, the key was wrong and only D was right.
- Q72: Wording: "then ... then the value of p" -> ", and ... the value of p".

#### Teacher should check
- Q2: Confirm the repair of the spring constant (100 to 400 N/m, stated in the text; the figure still shows 100).
- Q20: f(v) is treated as a pure ratio, as the original wording and solution do.
- Q26: SrSO4 is really sparingly soluble; the added assumption keeps the intended matching.
- Q37: D is true for Ka2 (fumaric), so the option now names Ka1.
- Q50: H2S2O5 is taken as the usual S–S bonded structure.
- Q70: Option C was repaired so that the printed key holds.

#### How this check was done
- The printed keys were NOT hidden during solving: blueprint.json, which contains them, was displayed in full at the start, against RULES.md. Every question was still worked from first principles, but "Solved = Printed" is not a blind confirmation.
- The key page and solutions (PDF page 19 onward) were opened only after all 75 were solved.

### TAPS25-P7-1JA

#### Changes made
- Q3: Restored the length symbol (missing glyph) as $\ell$; "disk" spelt "disc"; added "at this instant" for the position of A.
- Q6: Options C and D: the stray mark printed below the line before W is a minus sign; typed as W = -(...). "slides completely of the table" -> "off the table".
- Q7: Added that each inclined face makes angle alpha with the horizontal and that the arcs in the figure should be ignored. The figure draws alpha between the floor and the normals, which would give N2 = m1g/sin(alpha) and make A, B and C wrong. Figure not edited.
- Q9: Added "initially relaxed" for the spring; without it the deformations are not fixed.
- Q10: Added g = 10 m/s^2 (needed, not given).
- Q10: (Q) "protected" -> "projected"; (R) added "inside" to the cylinder.
- Q11: Added "All surfaces are smooth" (friction on the faces would change the result); grammar "collisions are occur" fixed.
- Q12: Added g = 10 m/s^2.
- Q14: Removed "as shown in figure" (the paper has no figure for this question); added "horizontally".
- Q17: Added the unit "(in J)".
- Q20: Grammar: "following with ... to quantitative precipitation" -> "followed by addition of ... to quantitatively precipitate".
- Q23: KEY CHANGED A,B,C,D -> A,C,D: 1 mol FeC2O4 needs 0.6 mol KMnO4, so B (1.5 mol) is false. The printed solution itself shows 0.6 mol for 3 electrons.
- Q23: Added "(Each statement refers to the exact amount of oxidising agent required.)" so an excess cannot justify B; removed the repeated "in acidic medium" in B.
- Q25: Added a stem (the paper has none) saying a List-I entry may have more than one match.
- Q27: Added the stem "Match List-I with List-II." (the paper has none).
- Q29: Added "(structural isomers only; ignore stereoisomers)": counting enantiomers of sec-butyl formate would give 10.
- Q32: Added "using the same indicator"; sentence tidied.
- Q33: Removed an empty entry (double comma) in the list of acids.
- Q37: Grammar: "The value of alpha ... unique solutions are" -> "The values ... a unique solution are".
- Q38: "is/are true" -> "is true" (single-correct section).
- Q41: (C) "an AP" -> "the AP"; (D) "50th terms" -> "50th term".
- Q44: (P) "+ 3 sinA sinB sinC" -> "- 3 sinA sinB sinC"; as printed, P matches no entry. The printed solution uses the minus sign.
- Q44: (S) "2(s - Delta^2)" -> "2(s - 12 Delta^2)" and (5) "p = 1, r = 8" -> "p = 12, r = 8": p = 1 with abc = 2 is impossible (a^3+b^3+c^3 >= 3abc = 6).
- Q44: Removed the q values from List-II: with them the cubic does not have three positive real roots (e.g. p=14, q=5, r=8). q is not needed.
- Q44: Added the meaning of Delta and s.
- Q45: Added that a List-I entry may have more than one match ((Q) is true for both pi/2 and 2pi/3).
- Q48: Grammar: "... is S" -> "be S".

#### Teacher should check
- Q7: The figure contradicts the key; confirm the added sentence is acceptable (the other fix is to change options A-C to sin and cot).
- Q23: Changed key A,B,C,D -> A,C,D.
- Q33: The printed list has a blank entry (", ,"), so a formula may have been lost. The printed solution also names H2S2O5 and (HNO)2, although its key is 1; H2S2O5 has an S-S bond.
- Q44: This question was impossible as printed and was repaired (List-I P and S, List-II values). The key stays A.
- Q48: x = 3 is counted as a solution (0^4 = 0^2), as the printed solution does.

### TAPS25-P7-2JA

#### Changes made
- Q1: wording: "semi circular" -> "semicircular"; "Find out the distance ... of this part from O ... is" -> "The distance ... of the remaining part from O ... is"
- Q2: wording: "Man does not leave" -> "The man does not leave"
- Q2: "as show in figure" -> "as shown in the figure" (typing)
- Q3: wording: "stick" -> "sticks"; "Then the velocity v for which" -> "The value of v for which"; quotes around A and B removed
- Q4: wording: "two block" -> "two-block"
- Q4: "sufficient large" -> "sufficiently large" (grammar)
- Q5: wording: "until time t - (Girl is initially at rest)" -> "until time t. (The girl is initially at rest.)"
- Q6: wording: "both men are running from the opposite ends ... as shown" -> "Both men start running from the opposite ends ... in the directions shown"; options now start "the value", "the displacement"
- Q6: "L/4 v", "L/2 v" typed as L/(4v), L/(2v)
- Q7: "A and B are constants" -> "A and B are positive constants"; needed for a physical equilibrium distance. "r^0" -> r0.
- Q8: wording: shared paragraph heading renumbered to the continuous question numbers
- Q8: wording: "from horizontal position ... from rest" reordered; "Hinge point is frictionless" -> "The hinge is frictionless"
- Q8: "(in N)" added; "as shown figure" -> "as shown in the figure"
- Q9: wording: shared paragraph heading renumbered to the continuous question numbers
- Q9: wording: same paragraph edits as Q8; "after release the rod" -> "after it is released"
- Q9: "(in rad/s²)" added
- Q10: wording: shared paragraph heading renumbered to the continuous question numbers
- Q10: wording: "angle between their velocities 60°" -> "an angle of 60° between their velocities"
- Q10: "each of mass m" added (mass was never defined); "mv²/p" -> "mV²/p" to match the velocity V
- Q11: wording: shared paragraph heading renumbered to the continuous question numbers
- Q11: wording: same paragraph edits as Q10
- Q11: "each of mass m" added to the shared paragraph
- Q12: "(with ω_max in rad/s)" added
- Q12: "[Take g = 10 m/s²]" added; g was missing and the answer depends on it
- Q13: wording: "turn table" -> "turntable"; "sec" -> "s"
- Q13: "[Take g = 10 m/s²]" added; g was missing
- Q14: "block" -> "the 20 kg block" (mass taken from the figure); "SI unit" -> "SI units"
- Q14: "[Take g = 10 m/s²]" added; g was missing
- Q15: wording: "surface of the sphere" -> "surface"
- Q15: "from rest" added (initial speed negligible) and "h is measured from the base"
- Q16: wording: "The figure shown is in equilibrium. Find out" -> "The system shown in the figure is in equilibrium. Find"
- Q16: "[Take g = 10 m/s²]" added; g was missing
- Q18: "name of:-" -> "name of the alkyl group (free valence at the open bond)"; the drawing is a group, not a compound
- Q19: wording: stray full stop after "0.006%" removed; "gm/mol" -> "g/mol"
- Q20: "Cyanuric Triazide have" -> "Cyanuric triazide has" (grammar)
- Q21: wording: "Select correct for" -> "Select the correct statement for"; "acid" -> "acids" in options
- Q23: wording: "added in the given gaseous mixture" -> "added to"
- Q23: "dissociated in SO2 and O2" -> "dissociated into SO2 and O2" (grammar)
- Q24: wording: "greater than of" -> "greater than that of"; "Compound of element of group 16" -> "Compounds of group 16 elements"
- Q24: key B,C,D -> B,D. (C) says "folded square shape only", which is false; the printed solution itself says a folded square "as well as angular" shape is possible.
- Q24: "SF6 polygon have" -> "The SF6 polyhedron has"; "BeCl2 have Diagonal Hybridization" -> "BeCl2 (gaseous monomer) has diagonal hybridisation", because solid BeCl2 is sp³
- Q25: wording: shared paragraph heading renumbered to the continuous question numbers
- Q25: wording: "the following questions" -> "the following question"
- Q26: wording: shared paragraph heading renumbered to the continuous question numbers
- Q26: wording: "the following questions" -> "the following question"; trailing colon removed
- Q27: wording: shared paragraph heading renumbered to the continuous question numbers
- Q27: "forms a polar compound with atom B (all possible combinations)" -> "forms a polar compound AB3 with atom B", so that carbon cannot also be A; "(ignore spin)" added for degeneracy
- Q28: wording: shared paragraph heading renumbered to the continuous question numbers
- Q28: shared paragraph edited as in Q27
- Q29: layout: the ten compounds are listed on one wrapping line instead of a grid
- Q30: added "(parent chain must contain the principal functional group and the C=C bond)"; without it the IUPAC 2013 rule (longest chain first) gives 6
- Q31: wording: "turn out that its volume has not changed" -> "its volume was found to be unchanged"; "molecular weight (in gram/mol)" -> "molecular mass (in g/mol)"
- Q31: "Equal volume of both gaseous substance were taken" -> "Equal volumes of the vapour and oxygen were taken" (wording)
- Q33: wording: "piston of 0.025 m²" -> "piston of area 0.025 m²"
- Q33: "fillings" -> "filings"; "(impurities do not react)" and "(in %)" added
- Q35: wording: "inequations" -> "inequalities"
- Q36: wording: "then values of" -> "then the value of"
- Q37: wording: "ordered pair" -> "ordered pairs"
- Q38: "number of solutions of (determinant) = 0" -> the determinant is named Δ, so that "= 0" does not wrap on a phone
- Q39: wording: options now start "the value", "the minimum value", "if"
- Q40: wording: "possible simplification" -> "possible simplification(s)"
- Q41: wording: "atleast" -> "at least"
- Q41: "a, b, c" stated to be real numbers
- Q42: wording: shared paragraph heading renumbered to the continuous question numbers
- Q42: shared paragraph reworded: f(x) defined as the polynomial and the equation as f(x) = 0
- Q43: wording: shared paragraph heading renumbered to the continuous question numbers
- Q43: key 3 -> 2. With f(x) = 12x² − 60x + 48 the equation has 2 solutions.
- Q44: wording: shared paragraph heading renumbered to the continuous question numbers
- Q44: wording: "eventually only have" -> "eventually has only"; "upto" -> "up to"; "Based on above information" line removed
- Q44: summation index in the shared formula n -> r (n was used as both index and limit)
- Q45: wording: shared paragraph heading renumbered to the continuous question numbers
- Q45: wording: "Based on above information" line removed; "... equals" -> "then the following expression equals"
- Q45: summation index in the shared formula n -> r
- Q47: "non-trival" -> "non-trivial"
- Q50: "different than unity" -> "different from unity" (grammar)

#### Teacher should check
- Q22: In (C) the drawings show 3-chloropentane and 1-chlorobutane, and in (D) a C8 and a C9 acid, so neither pair is isomeric. The printed solution says this is intended for both. If (C) was meant to be 1-chloropentane, the key would become B,D.
- Q24: Key changed from B,C,D to B,D. To keep the printed key instead, (C) would need rewording, e.g. "with four σ bonds and one lone pair".
- Q30: Convention-dependent: the added condition fixes the older (1993 / school textbook) rule, answer 5.
- Q43: The setter probably meant f(x)/12 = |x − 5/2| − 9/4 (i.e. x² − 5x + 4), which has 3 solutions. If you prefer that, change the left side to f(x)/12 and the key to 3.

### TAPS25-P8-JA

#### Changes made
- Q1: (A) "less than that Q" -> "less than that of Q" (grammar).
- Q2: Key A,C,D -> C,D. (A) is false: every speed in a higher window is lower than every speed in a lower one, whatever the sizes.
- Q2: Stem: added "keeps rising while it crosses all three windows", "one above another", "magnitudes of" and "Then:"; needed for C and D to be unique. Minor grammar.
- Q3: Stem slightly reworded ("spherical smooth cavity" -> "smooth spherical cavity").
- Q4: "in Fig." -> "in the figure"; "with the force" -> "with a force"; "upto" -> "up to"; "'t' is time" -> "t is time".
- Q5: "L1 and L2 represents angular momentum ... along their rotational axis" -> "magnitudes of their angular momenta"; "following(s)" -> "following".
- Q6: "The choose" -> "Then choose"; (D) "Moment of inertia the line AB" -> "about the line AB"; "centre c" -> "centre C".
- Q7: "that involves" -> "in which"; "colliding" -> "collides"; wording of the completely inelastic case shortened; "with possible values" -> "with their possible values".
- Q8: Added "(plank)" after platform; minor grammar.
- Q9: (T) "Friction is in direction same as that of initial velocity" -> "Initially friction is ..." to match (S). Minor grammar.
- Q10: Minor grammar in the list entries.
- Q11: Added "of equal cross-sectional area", "joined end to end" and "steady-state"; needed for a unique ratio.
- Q12: "Find the temperature θ (in degree Celsius) of" reworded only for flow.
- Q12: Added "steady-state".
- Q13: "circular base of the wire" -> "circular base of the cone"; "homogenous" -> "homogeneous".
- Q14: "centre of body" -> "centre of the ring"; sentence reordered as "Find ...".
- Q15: Added "(in m/s)" and "(Assume that it skids before it can topple.)".
- Q16: "each with a mass of 15 gram" -> "each of mass 15 g"; "mass(in kg)" spacing.
- Q16: Added "(Take g = 10 m/s^2)"; no value of g was given.
- Q17: Added "round off to two decimal places"; "goes through a light pulley" -> "goes over a light pulley".
- Q18: Added units "m" for R and "where x is in metre".
- Q19: (D) "containing odd electron" -> "containing the odd electron".
- Q19: "orders given below is/are" -> "orders is/are".
- Q20: "information(s)" -> "statement(s)"; word order in (A), (B).
- Q21: Added "the water formed condenses" and "gaseous"; without it (B) is false (water would be 2/11 of the products). Minor grammar.
- Q22: "liberate" -> "liberates".
- Q23: Stem reworded for grammar ("lobe of tetrahedral", "present at corner of cubes").
- Q24: "incorrect statement" -> "incorrect statement(s)"; minor grammar. Reaction arrow typed in KaTeX.
- Q25: The question had no stem; added "Match the compounds in List-I with the features in List-II."
- Q26: Added a stem, the premise "a more stable carbanion has a longer half-life", and a note that the drawn CH2 should be CH (the figure shows a five-bonded carbon; figure not edited).
- Q26: "sec" -> "s".
- Q27: The question had no stem; added "Match List-I with List-II"; "Molecular weight" written as M; "oxidies" -> "oxidises".
- Q28: The question had no stem; added "Match the species in List-I with the features in List-II."
- Q29: "sum of locants" -> "sum of the locants".
- Q30: Punctuation: stem ends with "?" instead of ":".
- Q31: Structures laid out as a wrapping row (commas between them dropped).
- Q32: Removed the factor 10^-1 ("equivalent weight is x x 10^-1" -> "is x"), which made x = 820 against the key and solution value 82.
- Q32: Added "completely reduced"; grammar; "Round of" -> "Round off".
- Q33: "ml" -> "mL".
- Q33: Added "(Answer to two decimal places.)"; minor grammar.
- Q34: Stem reworded for grammar.
- Q36: "For how many of the following species" -> "For how many of the following is".
- Q37: "Then the locus of point P is" -> "which of the following is/are part(s) of the locus" (the locus is the union of two curves); "xRy" -> "xOy".
- Q38: "is/are" stem punctuation tidied.
- Q39: "parallelogram PQRS" -> "parallelogram with vertices P, Q, R, S" (that order is self-crossing); "intersects L1 and S" -> "intersects L1 at S"; minor grammar.
- Q40: "For fixed natural number n" -> "For every natural number n ... always divisible"; for n = 1 or 5, (D) would also be true.
- Q42: "such that f(i,j,k) = ..." -> "and let f(i,j,k) = ...".
- Q43: (I) "system of equation" -> "system of equations".
- Q43: (III) "|2(p+q)| is" -> "a possible value of |2(p+q)| is" (it can be 5 or 10).
- Q43: "is only CORRECT" -> "is the only CORRECT".
- Q45: (D) "II → R" -> "II → P,R": B = C satisfies (II), and the printed solution also finds isosceles or right.
- Q45: "obtuse angle", "right angle", "acute angle" -> "... angled".
- Q46: The question had no stem; added "Match List-I with List-II."
- Q47: Ending "is -" -> "is:".
- Q48: Removed the answer blank "_______".
- Q48: "Coordinate of any point P are" -> "The co-ordinates of a point P are".
- Q49: "then the value of a + c" -> "Find the value of a + c".
- Q50: Ending "equals." -> "equals:".
- Q50: Added "other than A" (at P = A the point D is A and the answer changes); minor grammar.
- Q51: "has non-trivial solution" -> "has a non-trivial solution".
- Q53: Added "where a, c, p, q, r are non-zero", so that lambda is determined.
- Q54: "Number of" -> "The number of"; "perfect square of natural number" -> "the perfect square of a natural number".

#### Teacher should check
- Q2: Changed key A,C,D -> C,D (printed solution itself says options 3 and 4).
- Q10: The printed solution gives the energy for (I) and (II) as m^2g^2L/8AY; the correct value is m^2g^2L/6AY. The keyed option does not use (T), so nothing changes.
- Q21: Assumption added: water condensed.
- Q24: (C) is taken as correct using the convention that both dz2 and dx2-y2 are "axial" d orbitals.
- Q26: Figure error explained in the stem, not edited. Half-life to stability link stated as an assumption.
- Q27: Unused entry (5) is printed as AsO4^- (an unrealistic charge); left as printed because no option uses it.
- Q32: Stem repaired (10^-1 removed) so that the printed key 82 is right.
- Q33: Printed accepted range 30.30 to 30.40 kept; the exact value is 30.33.
- Q36: Convention: KF + HF is counted as an ion-dipole (r^-2) case, not a dipole-type hydrogen bond.
- Q45: Option (D) repaired; key letter unchanged.

### TAPS25-P8-JM

#### Changes made
- Q1: added "Take the collision as perfectly elastic and the wall as very massive"; "highly elastic" alone does not fix the answer
- Q2: copy-edit: comma after "vertically down" removed
- Q2: key D -> C; the printed solution itself derives MV0/sin(theta), which is option C
- Q3: copy-edit: "mass center" -> "mass centre"
- Q3: added "while both are in flight"; after one particle lands the path of the mass centre changes
- Q4: copy-edit: "on frictionless table" -> "on a frictionless table"
- Q5: copy-edit: "revolution" -> "revolutions" in (B), (D)
- Q6: copy-edit: "the wheel" -> "a wheel"
- Q6: added "light string that does not slip, frictionless axle"; needed for a unique answer
- Q9: "Speed in maximum" -> "Speed is maximum"
- Q10: copy-edit: "steel beam" -> "a steel beam"
- Q10: unit of alpha "/°C^-1" -> "°C^-1"
- Q12: copy-edit: "fixed wall" -> "a fixed wall"
- Q12: added g = 10 m/s^2 and a note that the unit of alpha in the figure is per °C
- Q13: copy-edit: "r1 & r2 both decreases" -> "r1 and r2 both decrease"; punctuation
- Q14: added latent heat of ice 80 cal/g and specific heat of water 1 cal/g°C
- Q16: copy-edit: "temp" -> "temperature"; first sentence repunctuated
- Q17: copy-edit: "wavelength" -> "wavelengths"
- Q18: copy-edit: "sec" -> "s"
- Q19: copy-edit: "from Sun" -> "from the Sun"; "statement is" -> "statements is"
- Q20: copy-edit: "is temperature" -> "is the temperature"
- Q21: copy-edit: "cal/gk" -> "cal g^-1 K^-1"; "temp" -> "temperature"
- Q22: copy-edit: "It forms" -> "The combination forms"; unit °C^-1 stated
- Q22: added "take the mid-line of each strip to expand freely"; with full bimetal stress theory and equal moduli the value would be 8/3
- Q23: copy-edit: "Young modulus" -> "Young’s moduli"
- Q23: added "uniform" for the rod
- Q24: punctuation fixed and "figure not to scale" added, since BC is drawn about equal to AC
- Q27: copy-edit: "form dimer" -> "form a dimer"
- Q28: copy-edit: "and" placed between the two structures of each option
- Q29: copy-edit: "IUPAC name of [structure] is" -> "of the following compound is", structure below
- Q31: copy-edit: "shown below" added; "Can not" -> "Cannot"
- Q32: the three structures (A)-(C) were line-thickened (kit.py thicken) because one bond in (C) was almost invisible; no content edited
- Q33: copy-edit: "gm" -> "g"; "aluminium sulphides" -> "aluminium sulphide"; "with ... gives" -> "with ... to give"
- Q34: "from 0°C at 100°C" -> "from 0°C to 100°C"; misplaced symbol restored; density unit stated
- Q36: copy-edit: "ml" -> "mL"
- Q37: copy-edit: "ml" -> "mL"; "are heated" -> "is heated"
- Q37: added "and cooling to room temperature" so that water condenses
- Q38: copy-edit: "ml" -> "mL"
- Q38: option (D) N2O = 280 mL -> 28 mL (typo, total is 60 mL)
- Q39: copy-edit: two-column match table stacked as two tables for phones
- Q40: key C -> B; statement 2 is a true statement (hydrogen maleate ion), so "false" cannot be justified. "both exist in different physical state" -> "exist in different physical states"
- Q41: copy-edit: grammar: "contain" -> "contains", "have" -> "has" and similar
- Q41: spelling "hundreads" -> "hundreds", "alltropic" -> "allotropic"
- Q43: copy-edit: "compare to" -> "compared to"
- Q43: (D) "Keesom force increases more rapidly compare to debye force as interparticle distance shrinks" -> "For freely rotating molecules, Keesom and Debye interaction energies both vary as 1/r^6"; the original made a second incorrect option
- Q43: (A) "Fatty Polar molecules" -> "Short, fat polar molecules"
- Q44: copy-edit: grammar: "have" -> "has", "contain" -> "contains"
- Q45: "Total number of of atoms are in one plane" -> "Total number of atoms in one plane"
- Q46: copy-edit: "the carbocation [figure]" -> "this carbocation", figure below
- Q47: copy-edit: "ml", "gm/ml" -> "mL", "g/mL"
- Q49: copy-edit: grammar and punctuation
- Q49: spelling "abundent" -> "abundant"
- Q51: opening "If" -> "Let" to complete the sentence
- Q56: added "a, b are real"
- Q57: second-row first entry cos(pi/63) -> cos(pi/72); as printed the determinant is about 8e-7, not 0, which would make "none of these" correct
- Q58: moved the determinant to its place in the sentence
- Q59: List-I rows relabelled (A)-(D) -> (P)-(S) to avoid clashing with the option letters; lists stacked for phones
- Q61: copy-edit: "R and r is" -> "are"
- Q63: "length of the tangents" -> "lengths of the segments, cut off inside the triangle, of these tangents"
- Q65: copy-edit: "Statements 1 is" -> "Statement 1 is"
- Q66: copy-edit: "integer" -> "integers"
- Q71: copy-edit: "one of the bisector" -> "One of the bisectors"
- Q72: added "for any one permissible value of theta"; with theta free there are infinitely many points
- Q73: added "always" to "one of the roots"; the other root depends on the triangle
- Q74: copy-edit: "In equilateral" -> "In an equilateral"

#### Teacher should check
- Q2: Key changed from D to C. The printed solution agrees with C.
- Q22: Assumption added for the intended simple model. The data imply an unrealistically large difference in expansion coefficients.
- Q32: Comparing the "stability" of a cation, an anion and a radical is a convention; B is the usual textbook answer.
- Q40: Key changed from C to B. No worked solution is printed. If statement 2 was meant to be judged false, reword it rather than restore C as it stands.
- Q43: Option (D) replaced; (A) reworded (in-line arrangement is favoured by short, broad dipoles).
- Q44: Statement (1) speaks of cationic and anionic parts, which solid N2O3 does not really have; it is taken as false. No worked solution is printed.
- Q46: (i) 1-phenylethyl vs tert-butyl follows the usual resonance-over-hyperconjugation order.
- Q49: Statement (3) counts the empty 5f and 5g orbitals (16 in all), as the key intends.
- Q57: Data typo corrected; the printed solution uses pi/8 - pi/9 = pi/72.

#### Process note
- Blind solving was not complete for every question: an early look at the start of blueprint.json showed the printed keys for Q1-Q25 and the key for Q26 before they were solved.

### TAPS25-P9-1JA

#### Changes made
- Q1: 'from the point of a ground' -> 'from a point on the ground'.
- Q3: 'filled in a container' -> 'completely fill a container': needed for any overflow.
- Q3: Options: $\ell$ -> $L$ to match the figure.
- Q3: Option (B): 'A$\ell$g$\Delta$T' -> $AL\gamma\Delta T$ (g was a misprint for gamma).
- Q6: 'in meter' -> 'in metre'; added unit 'm' after x=3 in (C); '19J' spacing.
- Q9: Grammar: 'object' -> 'objects', 'do no emit' -> 'do not emit', 'continue' -> 'continues', 'only absorbs' -> 'only absorb'.
- Q10: Grammar: 'End A and B' -> 'Ends', 'maintain' -> 'maintained', 'the rod' added; unit 'm' added in (D).
- Q11: '(in Watt)' -> '(in watt)'; 'Common Content' heading -> 'Common paragraph' (applies to all linked questions).
- Q13: 'thermodynamics cycles are' -> 'thermodynamic cycles are', 'diagram' -> 'diagrams', 'number of moles is 4 moles' -> 'is 4'; unreadable glyph typed as ln 2.
- Q13: Accepted answer 21.33 -> range 21.3 to 21.34, so rounding to one decimal is not penalised.
- Q14: 'during cycle' -> 'during the cycle'.
- Q15: Added g = 10 m/s^2 (the answers depend on it) and 'light string wound on the cylinder, ideal pulley'.
- Q16: Added g = 10 m/s^2 (the answers depend on it) and 'light string wound on the cylinder, ideal pulley'.
- Q17: 'all collision' -> 'all collisions'.
- Q18: Added 'perpendicular to its plane' for the axis; spelling 'cirumference' -> 'circumference'.
- Q19: Added 1 cal = 4.2 J and the assumption about the condensed water and losses.
- Q21: Added the filling order and 'Hund's rule is not to be imposed': with Hund's rule the maximum in (C) would be 16 and no option would be right.
- Q23: Grammar only ('there' -> 'their').
- Q24: 'fluoro propene' -> 'fluoropropene'.
- Q25: 'central metal atom' -> 'central atom'.
- Q26: '4 / 3 member single chain silicate' -> 'open (non-cyclic) chain of 4 / 3 tetrahedra', because an infinite single chain gives different counts.
- Q27: (A) 'can act as Lewis base but not as Lewis acid' -> 'can act as a Lewis base because its oxygen atom has lone pairs': the 'not as Lewis acid' claim is not defensible.
- Q28: (C) 'less than u_mp' -> 'less than the initial most probable speed': the fraction below the current u_mp does not change with temperature.
- Q29: (B) added 'At the same temperature ... on average ... per collision'.
- Q30: Key 5 -> 4: the printed solution counts pyrosilicic acid, which has no S, P, Se or As. Stem reworded to say the acid must contain one of them.
- Q32: Punctuation: ':' -> '?'.
- Q33: Added '(Enter the label.)'.
- Q34: Added 'volumes additive'.
- Q35: Added 'volumes additive'.
- Q36: 'structure = x, structure = y' written out in words.
- Q37: Named the two relations needed.
- Q38: 'decomposed' -> 'decomposed completely'; 'combust' -> 'complete combustion of'; double full stop removed.
- Q40: Added 'If' at the start.
- Q43: 'are two circles & they are mirror image w.r.t.' -> 'be two circles which are mirror images of each other in'; 'tangent' -> 'tangents'; '&' -> 'and'.
- Q44: '4 units' -> '4 square units' in (B).
- Q49: Stem grammar reworked: 'for which there is a non trivial solution, if (x1,y1,z1) is such a solution and ... = K'.
- Q51: Added 'of non-zero radius'; key 170 -> 169. The printed 170 counts a = 169, a point circle.
- Q53: Added 'integers, a > 0'; otherwise -2 also fits.
- Q55: Reworded so that only the constant root is asked (the other root ac/(a-c)^2 varies); added a is not equal to c.

#### Teacher should check
- Q15: Plank is called smooth yet the cylinder 'rolls without slipping'. With zero friction the kinematics come out exactly consistent, so the wording was kept.
- Q21: Confirm the added convention for option (C).
- Q27: Confirm the reworded option (A).
- Q30: Changed key (5 -> 4). If Si was meant to be in the list, the answer would be 5.
- Q33: C3 vs C4 is a fine distinction (same conjugation length; primary preferred). Printed solution gives no real argument.
- Q51: Changed key (170 -> 169). To keep 170 the stem would have to count the point circle.

### TAPS25-P9-2JA

#### Changes made
- Q1: "is hinged" -> "is hinged at its upper end (smooth hinge)"; "released" -> "released from rest".
- Q2: "A small block mass of m" -> "A small block of mass m" (typo).
- Q4: Added "thin" and "the surroundings of the outermost shell are at negligibly low temperature"; needed for option A.
- Q6: Added "heat enters only through the curved wall", "ln 2 = 0.693" and "1 cal = 4.2 J"; needed for options A and B.
- Q7: Added "Neglect air resistance" to the shared paragraph.
- Q8: Added "Neglect air resistance" to the shared paragraph.
- Q10: Efficiency symbol printed as n_th typed as η_th.
- Q11: Added "without slipping"; "Tensile force" -> "total tensile force (both joints together)", since one cross-section alone would give 0.25.
- Q12: "due the its motion" -> "due to its motion"; added "without slipping" to the shared paragraph.
- Q14: Added "in a thermally insulated container"; accepted range 375.00~376.00 -> 375~375.03 (exact value 375.02; 376 is wrong).
- Q15: Added a note that the figure label "Pistion" means piston.
- Q16: Added a note that the figure label "Pistion" means piston.
- Q17: "round trip due west for a certain distance, turn back and reach the destination" -> "fly due west, turn back and return to its starting point"; added that the turning time is negligible.
- Q18: Defined θ as the angle between the normal to the shaded section and the rod axis; capital M in the printed formula -> m.
- Q22: Key B,C -> B,C,D. The printed solution rejects D because the enol is aromatic, but experiment shows the keto form predominates. Stem "In which of the following options, the given tautomer" -> "In which of the following is the given keto tautomer".
- Q23: Potential-energy graph lines thickened with kit.py so they stay visible on phones (content unchanged).
- Q25: Added "R = 0.0821 L atm K⁻¹ mol⁻¹" and that the atmospheric pressure in the figure is 1 atm.
- Q26: "molecule" -> "species" in statement III (it is an ion).
- Q27: Option C: last entry Cs⁺ -> K⁺. As printed, no option was correct, since aqueous ionic mobility is K⁺ lt Rb⁺ ≈ Cs⁺.
- Q30: "Report for [xz/y]" -> "Find xz/y" (square brackets could be read as greatest integer).
- Q31: "a polyphosphoric acid" -> "a linear polyphosphoric acid" (cyclic (HPO3)4 also has 4 P–O–P and would give 8).
- Q32: Question "Which of the following compounds dissolve in NaOH solution" -> "How many ... react almost completely with aqueous NaOH to form a sodium salt"; key 6 -> 5. The printed 6 counts MeOH (which merely mixes) but not EtOH.
- Q33: "Which of the following compounds dissolve in NaHCO3 solution" -> "How many ... liberate CO2 from aqueous NaHCO3"; key 6 -> 5. The printed 6 counts p-nitrophenol.
- Q36: Added the formula [B₂(O₂)₂(OH)₄]²⁻ for the peroxoborate ion; "occuring" -> "occurring".
- Q42: "shall have a repeated roots" -> "shall have repeated roots".
- Q49: "all smallest integral value" -> "the smallest integral value".
- Q53: Added "passing through A" (otherwise the radius is not unique); "it’s tangent" -> "its tangent".

#### Teacher should check
- Q14: Range narrowed from 375–376. Confirm that answers such as 375.5 or 376 should no longer be accepted.
- Q22: Changed key. Many coaching keys assume the aromatic 3-hydroxyfuran wins; the measured equilibrium says the opposite. Confirm you accept B,C,D.
- Q27: Option C was edited (Cs⁺ to K⁺). The printed solution only discusses bond angle. Please confirm.
- Q32: Changed wording and key. The printed list is (i),(ii),(v),(vi),(viii),(ix). Confirm you do not want methanol counted.
- Q33: Changed wording and key. p-Nitrophenol does partly dissolve in NaHCO3 but gives no CO2 test. Confirm.

#### How this was checked
- Not a fully blind solve: `blueprint.json`, which holds the printed keys, was displayed in full at the start. Each answer was still derived from the question before the key and solution pages (18 onward) were opened.
- Outside sources were searched only for Q22 (furan-3(2H)-one tautomer). Other chemical facts and constants rest on standard knowledge.
- Printed-solution slips that do not affect a key: Q24 states 1×10⁻³ mol Cl2 (correct value 1.5×10⁻³).
- No correction sheet was supplied.

### TAPS25-P10-JM

#### Changes made
- Q1: Added "Take g = 10 m/s² and density of water 1000 kg/m³" (not printed; g = 9.8 would give 32.7 kN, which is not an option).
- Q2: "A sphere of relative density σ ... has concentric cavity" -> "A sphere made of a material of relative density σ ... has a concentric cavity" (σ is that of the material, not of the hollow sphere).
- Q2: Language only: "of , if it just floats" word order tidied; "of" before outer diameter added.
- Q3: Language only: "motion of air bubble" -> "motion of the air bubble"; "x & y" -> "x and y".
- Q4: Language only: "is shown in the Figure" -> "is as shown in the figure".
- Q5: Option (B) 0.99 m -> 1.0 m. The realistic cable shapes give 1.02 to 1.03 m, and the two-straight-line estimate gives 0.998 m.
- Q5: "Span." -> "The span"; wording tidied.
- Q6: Language only: Added "faces" before (1),(2),(3),(4) and "the" in several places; "and when system" -> "When the system"; "then equivalent" -> "the equivalent".
- Q9: Added the symbols (∪) and (∩) after "Concave up" and "Concave down"; "Match with correct List I with List II of correct shape" -> "Match List-I with the correct shape of meniscus in List-II"; List-II placed below List-I.
- Q9: Language only: "large dish filled with water, as shown in figure" -> "as shown".
- Q10: Language only: "monoatomic" -> "monatomic".
- Q11: Added "Along AB the gas moves steadily from the lower curve towards the upper one, crossing each adiabat in between only once". For a general straight line AB the sign of the net heat can depend on slope and position, which would make (C) and (D) defensible.
- Q12: Language only: "carnot" -> "Carnot"; "used as refrigerator" -> "is used as a refrigerator"; "body having lower temperature" -> "body at lower temperature"; "150J" -> "150 J".
- Q13: Language only: "both rod and disc has" -> "have"; "the ω" -> "then ω".
- Q14: Language only: "density ρ kg/m² as shown" -> "density ρ kg/m² shown"; "then find the value" -> "Find the value".
- Q15: Language only: "thermal conductivity K1 and K2" -> "conductivities"; "two rod system" article added.
- Q16: Language only: "reaches to B" -> "reaches B"; "it reaches from A to B" -> "it goes from A to B"; "if AC line is diameter" -> "line AC is a diameter".
- Q17: "temperate" -> "temperature".
- Q17: Language only: "of 100 cm, length sealed" -> "of length 100 cm, sealed"; "contain" -> "contains".
- Q19: Language only: "then find power lost" -> "find the power lost".
- Q20: Language only: "The :-" -> "Then:"; "center" -> "centre".
- Q21: "is connected" -> "are connected".
- Q22: "A particle is given a certain velocity v at point P ... on a hemispherical smooth surface" -> "A small bead threaded on a smooth fixed semicircular wire is given a velocity v at P". As printed, with v = 4 m/s the particle needs N = −0.5mg at P, so it leaves a surface at once and never reaches Q.
- Q22: "normal reaction of surface becomes equal to particle's weight" -> "the force by the wire on the bead is vertically upward and equal to its weight" (on a wire, a downward force equal to mg would also fit and give √48 m/s).
- Q23: Work done 0.4 J -> 0.6 J, key 73 -> 72. With the figure's geometry the hanging chain's COM is at 71.9 cm, so the work must be 0.62 J; 0.4 J contradicts the figure.
- Q23: Added "g = 10 m/s²" and "slowly"; "is hanged ... its becomes" -> "hangs ... it becomes".
- Q23: Language only: "Mass of chain" -> "The mass of the chain"; "height of COM" -> "height of the COM".
- Q24: Language only: Sentence on diameters reworded ("from 1 mm to 0.5 mm from one end to other" -> "from 1 mm at one end to 0.5 mm at the other"); "is" -> "are"; "hemispheric" -> "hemispherical"; "with tube" -> "with the tube".
- Q25: Added "where α and β are coprime integers".
- Q25: Language only: "monoatomic" -> "monatomic".
- Q26: Language only: "ring flipping in the following compound" -> "of the following compound".
- Q29: Language only: "the organic compound" -> "an organic compound".
- Q31: Language only: "IUPAC nomenclature for" -> "IUPAC name of".
- Q32: Language only: Options: "If both assertion and reason ..." -> "Both assertion and reason ..."; "If assertion" -> "Assertion".
- Q33: Language only: "Spin only magnetic moment of dipositive ion" -> "The spin only magnetic moment of the dipositive ion".
- Q34: "Sellect correct code for your answer" -> "Select the correct code"; added a line saying which statements to match.
- Q35: List-I labels A-D -> (i)-(iv) and List-II labels I-IV -> (1)-(4), in the table and all options, because A-D clash with the option letters.
- Q36: Language only: Added question mark.
- Q37: Language only: "Zr have higher IE" -> "Zr has higher IE"; "same radius" -> "the same radius".
- Q39: "Compound of a metal M is M2O3" -> "An oxide of a metal M is M2O3".
- Q40: As printed, (B) "2 : 1", (C) and (D) "97%" are all wrong. (B) -> "2 : 3", (D) "nearly 97%" -> "nearly 96%", so only (C) is incorrect. The printed solution used y/3 instead of 2y/3 for the zinc that reacts.
- Q40: Added "Identical portions of the sample are used"; grammar tidied ("compare" -> "compared", "seperately" -> "separately").
- Q40: Language only: Units "ml" -> "mL", "gm" -> "g"; "Mwt" -> "Molar mass".
- Q41: Language only: "slope of P-V Curve" -> "slope of the P-V curve"; "vander waal" -> "van der Waals".
- Q42: "involved in second titration" -> "formed in the second titration, counted by the law of equivalence of that redox reaction". KOH is a product, and counted as a plain base it would be 1 meq, making (A) and (B) wrong too.
- Q42: Added "(the impurities are inert)" and the molar mass of Ca(OH)2; grammar tidied ("dissolve" -> "dissolves", "is requires" -> "are required", "miliequivalent" -> "milliequivalent").
- Q43: Language only: "PV isotherms comparison between" -> "A comparison of the PV isotherms of".
- Q44: "close rigid container" -> "closed rigid container".
- Q44: Language only: "Most suitable graphs among the following options which correctly shows variation between ... v/s" -> "Which of the following graphs most suitably shows the variation of ... with".
- Q45: "49% H2SO4" -> "49% H2SO4 by mass".
- Q45: Language only: "Generally commercial hydrochloric acid is prepared using above method" -> "Commercial hydrochloric acid is generally prepared by the above method"; "using following steps" removed; "gm" -> "g".
- Q47: Language only: "w.r.t." -> "with respect to the"; "&" -> "and".
- Q48: Added "Assume the usual (n + l) filling order continues".
- Q49: "Tyler series" -> "Taylor series"; "vander waal's" -> "van der Waals"; added "(in K)".
- Q49: Language only: "as follow" -> "as follows"; "upto" -> "up to".
- Q50: Language only: "color" -> "colour"; the two sentences describing the methods shortened, same meaning.
- Q51: Language only: "complete set of solution is" -> "the complete set of solutions is".
- Q52: Language only: "two parabolas y² = x & ..." -> "the two parabolas y² = x and ...".
- Q53: Language only: Added "If" before the sum in the Assertion (it was missing).
- Q55: Language only: Added "the" before focus and vertex.
- Q57: Language only: "has the value equal to" -> "is equal to".
- Q59: List-I labels (A)-(D) -> (i)-(iv) and List-II labels (I)-(IV) -> (1)-(4), in the table and all options (clash with option letters); added "a List-II entry may be used more than once" and "the value of N is".
- Q59: List-I items reworded as sentences ("If ... then" -> statements; "Number of real solution(s)" -> "The number of real solutions") and set as lines instead of a table, which was cut off at 390 px.
- Q60: "is passing through fixed point" -> "always passes through a fixed point".
- Q65: Language only: "two dimension plane" -> "two dimensional plane"; "of the L" -> "of L".
- Q66: "then value of λ" -> "then a possible value of λ is" (there is a second root, −5/3).
- Q67: Language only: "product of all possible values" -> "find the product of all possible values".
- Q68: Language only: "co-ordinate axes": added "the".
- Q69: Language only: Added "the" and "its" before parabola, focus.
- Q71: "touch ... cut" -> "touches ... cuts".
- Q72: Circle (y − 5)² -> (y − 3)². The printed solution itself uses centre (4,3); as printed the answer is √41 + 4, not 9.
- Q74: Language only: "Number of possible integral value of y such that" -> "The number of possible integral values of y, where".
- Q75: Language only: Sentence reordered slightly ("relatively prime"), same meaning.

#### Teacher should check
- Q5: Option B changed to 1.0 m; confirm.
- Q11: Condition added to the stem; confirm.
- Q22: Situation changed from a surface to a bead on a wire; confirm. The figure is unchanged.
- Q23: Data and key changed (0.6 J, 72). To keep the printed version (0.4 J, 73), accept that the data are not physically consistent.
- Q40: Two options changed; confirm.
- Q42: Wording clarified; confirm.
- Q72: Question changed to match the printed solution and key; confirm.


## TAPS 2025-26 complete (30 Dec 2026)
All 16 papers are on the site, with their PDFs in TAPS/2025-26/ (teacher supplied them after the public-access warning). This replaces the older note that P10-JA and the PDFs were missing.

### TAPS25-P10-JA

#### Changes made
- Q1: stem sentence rearranged so that it reads correctly with the added data
- Q1: (D) "15 g of ice" -> "15 g of ice at 0 °C" and "(latent heat of fusion 80 cal/g)" added; needed to fix the heat in D
- Q2: "Newton kinetic ball stress reliever gadget" -> "Newton's-cradle stress reliever"; grammar of the stem tidied
- Q2: "collisions are elastic" -> "collisions are elastic, head-on and take place one pair at a time"; the touching balls must be treated as successive two-body collisions
- Q3: "are same"/"are different" -> "is the same"/"is different" in (A), (B), (C) (grammar)
- Q5: "Which of the following curves represents" -> "Which of the following curve(s) represent(s)" and "for an ideal gas" added; two options are correct and the law pV = nRT is needed
- Q6: "upto" -> "up to", "density of liquid" -> "density of the liquid" (grammar)
- Q6: "emerging form the hole" -> "emerging from the hole" (typo)
- Q7: "an acid (of relative density 1.7)" -> "an acid of relative density 1.7" (punctuation)
- Q7: "density of water = 1000 kg/m³" added (not stated); key 54.88 -> range 54.85~54.9 so that 54.9 is accepted
- Q8: "as shown" and "sin 37° = 0.6" added
- Q8: "g = 10 m/s²" added (not stated; the key needs it)
- Q9: "J/k" -> "J/K"; "ideal diatomic gas, R = 8.314" added; key 5.40 -> range 5.38~5.42 for rounding of R and logarithms
- Q10: "from rest ... through the same distance" added; needed for the time ratio to fix μ
- Q11: "with the constant angular velocity" -> "with constant angular velocity"
- Q11: "(in cm)" and "g = 9.81 m/s²" added (neither stated); key 14.70 -> range 14.69~14.72 (g = 9.8 gives 14.69, π = 3.14 gives 14.72)
- Q12: "vertically released ... when the surface just touches" rearranged as held with A touching the water, then released
- Q12: "top surface A" -> "bottom surface A" (A is the lower end in the figure); "its shown" -> "as shown"; "Kg" -> "kg"; "g = 10 m/s², neglect viscous drag, large tank" added
- Q14: "as shown" added; "found to be" -> "is found to be"
- Q14: "A sphere" -> "A uniform solid sphere" (moment of inertia needed); "v⁰" -> "v0" (typo)
- Q15: "in sec" -> "in s"; "If the body is at rest ..." -> "The body is at rest ..." (grammar)
- Q16: "length" -> "lengths"; "angles subtended ... with ceiling" -> "angles made ... with the ceiling"
- Q17: "Find the distance moved ... If your answer is N fill N/5" -> "If the distance moved by the piston is N cm, fill in the value of N/5"; "compression" -> "initial compression" (wording only)
- Q18: "Then the value of n is." -> "then the value of n is" (punctuation)
- Q18: "at point P" added; "(n is positive)" added because n = -9 also satisfies 4/n²
- Q19: key B,C -> B: option C has no C2 axis, since any axis through the only methyl-bearing carbon cannot exchange its H with a ring bond
- Q20: "cannot exhibit optical isomerism?" -> "with the configuration shown, cannot exist as a pair of enantiomers?"; key A,D -> A,B,D because the drawn isomer B is meso (the printed solution says so too)
- Q21: "have" -> "has" in (A), (B), (C), (D) (grammar)
- Q22: "kJ/mole" -> "kJ/mol"; table labels "(Atomic no. = Z) P" -> "P (Z)" etc. and heading "Element (atomic no.)" shortened to fit a phone
- Q22: (D) "E+(g) → E-(g)" -> "E+(g) + 2e- → E-(g)" (charge was not balanced); the unprinted symbol is ℓ
- Q23: "may belongs" -> "may belong" in (A) and (B) (grammar)
- Q24: "gm" -> "g", "Mwt" -> "M", "less moles" -> "fewer moles"
- Q24: (A) "10.24%" -> "about 10.25%" (value is 10.249...); grammar: "small compare to" -> "smaller than", "occure" -> "occurs", "also get affected" -> "is also affected"
- Q25: punctuation added to the definitions of x and y
- Q26: "locants" -> "locants in the IUPAC name"
- Q27: reworded to ask for the sum over one formula unit of each oxide ("their oxide" was ambiguous); the asterisk symbol, missing from the print, typed as *
- Q28: "together in" -> "taken together, in the following"
- Q28: "Phosphorous" -> "Phosphorus", "Aceton" -> "Acetone" (spelling); "bonds" -> "double bonds"
- Q29: "gm" -> "g"
- Q29: equations balanced; "Auriferrous" -> "Auriferous"; "follows steps" -> "the following steps"; "(to two decimal places)" added; key 0.07 -> range 0.07~0.072 so 0.0714 is accepted
- Q30: "gm" -> "g", "ml" -> "mL", "Mwt" -> "M"
- Q30: I2O5 equation balanced (5CO, 5CO2); "hypo solution" glossed as sodium thiosulphate
- Q31: "(a pair of enantiomers counts as one)" added; otherwise 4 stereoisomers is also defensible
- Q33: "phosphorous" -> "phosphorus"; "cut by a knife" -> "cut off by a knife"
- Q34: "1.2 D. ." -> "1.2 D." (typo)
- Q35: "by multiplying it with 10" -> "after multiplying it by 10"; units of R typeset
- Q35: "volume (V) of one mole gaseous molecules" -> "actual volume (V) of the molecules themselves in one mole" (to separate it from b = 2.4 L); "very high pressure is 1/10 atm⁻¹" kept
- Q36: "has ratio" -> "have a ratio", "get reduced" -> "gets reduced" (grammar)
- Q36: "containers are rigid", "particle size" -> "particle diameter" added; grammar ("container" -> "containers")
- Q38: "The values of" -> "The value of" (grammar)
- Q39: "middle term of the A.P and G.P" -> "middle terms of the A.P. and the G.P." (grammar)
- Q40: (C) "on cordinate axes" -> "on the y-axis"
- Q41: "tangents on a parabola" -> "tangents to a parabola"
- Q42: "mid point" -> "mid-point"
- Q43: "(rounded off to two decimal places)" added; wording tidied; key 7.33~7.34 -> 7.33~7.334 (7.34 is not a correct rounding)
- Q44: sentence reordered; the print had "then the value of is N/31"
- Q46: "(rounded off to two decimal places)" added; spelling ("arithemetic", "number" -> "numbers"); key 8.46~8.49 -> 8.48~8.49 (8.46 and 8.47 are wrong values)
- Q47: "then value" -> "Then the value" (grammar)
- Q49: "then sum" -> "then the sum"
- Q51: "are respective angles" -> "are the respective angles"
- Q53: "&" -> "and"
- Q53: "parallel" added before the lines; intersecting lines have no non-zero distance between them
- Q54: "such that" -> "and" (sentence was incomplete)

#### Teacher should check
- Q8: g = 10 assumed for Q8 (g = 9.8 would give 9.64 N)
- Q11: Q11 unit (cm) and g = 9.81 were chosen to match the printed 14.70
- Q12: g = 10 assumed for Q12 (g = 9.8 would give 5.94 m/s)
- Q19: Q19 key changed from B,C to B
- Q20: Q20: if the question was meant about the constitution (all stereoisomers of B, including trans), the printed A,D applies; the wording now asks about the drawn isomer
- Q26: Q26: a numbering towards Br (2-bromo, with a 1(6) double-bond locant) would give 3; IUPAC avoids that compound locant, so 7 is kept
- Q35: Q35: the answer relies on b = 4 × actual molecular volume (answering b itself would give 24)

