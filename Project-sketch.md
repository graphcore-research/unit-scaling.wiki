# What message do we want to get across?

## In 3 words

Simple, stable scaling.

## In a sentence

u-µP combines and improves upon unit scaling and µP, to make scaling-up training more efficient, stable and simple.

## In a paragraph

1. We explain what µP and unit scaling are, along with their benefits and potential challenges. We argue for the value and sense in combining them.
1. We show that there exists a combined scheme (u-µP) which satisfies the theoretical properties of both unit scaling (out-of-the-box low-precision training) and µP (zero-shot HP transfer).
1. We present the benefits of the combined scheme:
    1. It improves efficiency by removing the need to sweep certain HPs (i.e. LR and loss scale, possibly LR schedule).
    1. Unit-scaled signals improve training stability (just numerics, or training dynamics too?), meaning we reduce chance of costly divergences.
    1. It's simpler and more intuitive to use than regular µP.
1. We present empirical results confirming that our scheme satisfies the theory behind both µP and unit scaling.
1. We present empirical results showing that our scheme scales to the training of LLMs.

## In a page

### We explain what µP and unit scaling are, along with their benefits and potential challenges. We argue for the value and sense in combining them.

This covers the intro and background sections [TODO].

### We show that there exists a combined scheme (u-µP) which satisfies the theoretical properties of both unit scaling (out-of-the-box low-precision training) and µP (zero-shot HP transfer).

This covers the method section [TODO].

### We present the benefits of the combined scheme:

More of the method section [TODO]

#### It improves efficiency by removing the need to sweep certain HPs (i.e. LR and loss scale, possibly LR schedule).

#### Unit-scaled signals improve training stability (just numerics, or training dynamics too?), meaning we reduce chance of costly divergences.

#### It's simpler and more intuitive to use than regular µP.

### We present empirical results confirming that our scheme satisfies the theory behind both µP and unit scaling.

Results section: small scale [TODO]

### We present empirical results showing that our scheme scales to the training of LLMs.

Results section: large scale [TODO]