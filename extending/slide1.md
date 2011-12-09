```cpp
static ptr<expr_list_t>
split_vec_to_list (const vec<str> &v)
{
    ptr<expr_list_t> ret = New refcounted<expr_list_t> ();
    for (size_t i = 0; i < v.size (); i++) {
      ptr<expr_t> e;
      if (v[i]) e = New refcounted<expr_str_t> (v[i]);
      else e = expr_null_t::alloc ();
      ret->push_back (e);
    }
    return ret;
}

//-----------------------------------------------------------------------

PUB3_COMPILED_FN(split, "rs");

ptr<const expr_t>
split_t::v_eval_2 (eval_t *p, const vec<arg_t> &args) const
{
    ptr<rxx> rx = args[0]._r;
    str s = args[1]._s;
    vec<str> v;
    split (&v, *rx, s);
    return split_vec_to_list (v);
}

//--------------------------------------------------------------------------

lib_t::lib_t () : library_t ()
{
   _functions.push_back (New refcounted<split_t> ());
}

```

  * [next](/wiki/extending/slide2)
