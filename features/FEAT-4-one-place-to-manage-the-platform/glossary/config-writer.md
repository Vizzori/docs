# Config writer

The part of plow's sealed core that writes the company's config repository: one commit for each
change a person made and the core allowed. Its identity can write that repository and no other, and
the bot-applier, which pushes what agents wrote, cannot write that repository at all.
