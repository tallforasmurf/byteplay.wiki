In a [talk found online](https://www.youtube.com/watch?v=ve7lLHtJ9l8) Ryan Kelley shows how to look for the code sequence

    LOAD_CONST  constant-evaluates-to-false
    POP_JUMP_IF_TRUE

or

    LOAD_CONST  constant-evaluates-to-true
    POP_JUMP_IF_FALSE

and eliminate those two instructions because the branch can never be taken. Such a branch could arise in Python 2 from code such as

    while True :
        do something

which compiles to

    LOAD_CONST  True
    POP_JUMP_IF_FALSE

In Python 3 the compiler does not do this. There may still be cases in Python 3 where such "dead" branches -- branches that can never be taken -- are created. However, I did not much like Ryan's code because he does the deletion of the two instructions from the CodeList in the middle of the loop that is inspecting the CodeList. Apparently that is OK in Python but it makes me all squeamy to read it.

So here is a version of a dead branch removal function that makes a list of dead branches, then removes them outside the loop.

    def remove_dead_jumps( func ) :
        'find and remove from a function, jumps that cannot be taken.'
        code_obj = Code.from_code( func.__code__ )
        code_list = code_obj.code
        dead_jump_list = []
        for i, (op, arg) in enumerate( code_list ) :
            if op == LOAD_CONST :
                next_op = code_list[i+1][0]
                if next_op == POP_JUMP_IF_TRUE and not bool(arg) \
                or next_op == POP_JUMP_IF_FALSE and bool(arg) :
                    dead_jump_list.append[i]
        # delete items from the end of the list up to the front
        for lc_and_jump_pos in reversed( dead_jump_list ) :
            del code_list[ lc_and_jump_pos : lc_and_jump_pos+1 ]
        func.__code__ = c.to_code()
        return func

It would be possible to write a similar function that looked for jumps that are *always* taken (just move the `not` from the first leg of the `if` to the second) and replace the two instructions with a single unconditional jump.
