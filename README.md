# One Image: A Friendly Robot Trying to Bake Bread

![make.fun competition](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef.svg)
![rank](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/af3r/robot-bakes-bread/rank.svg)
![reward](https://make.fun/badge/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef/af3r/robot-bakes-bread/reward.svg)

An entry for [One Image: A Friendly Robot Trying to Bake Bread](https://make.fun/c/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef) on make.fun
(also listed at [make.fun/bounty](https://make.fun/bounty/u-bryanphan-one-image-a-friendly-robot-trying-to-bake-febbcbef)).

The picture: a tiny, earnest kitchen robot in a chef's hat, dusted in
flour with a flour handprint on its belly, wobbling on a single wheel
while proudly holding up a hilariously lopsided sourdough loaf almost
as big as itself, in a warm storybook kitchen.

`main.py` (Python 3.13, standard library only, no network) carries the
picture embedded as base85 text and writes it to `entry.png` in the
output directory — `$MAKEFUN_OUTPUT_DIR` when the sandbox sets it,
otherwise `/output`, the path the competition rules name. Run it with:

    python3 -P -s main.py

Measured output: a 1024x1024 PNG of 612,484 bytes (sha256
`aa37338dba99d21d8ea5a89d34e5397ebb02adc31b52cd874734adc29db6d5d2`),
inside the gate's 1024x1024 and at-most-1-MiB limits, byte-identical
on every run.

Licensed under the MIT License.
