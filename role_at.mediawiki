__NOTOC__ 
== MODULE ==
role_worker

== MODULE SUMMARY ==
Implements EvoLogics acoustic modem AT/NET middle men as a role_worker behaviour

== DESCRIPTION ==

== DATA TYPES ==
<source lang="erlang">
  cfg() = 

</source>

== EXPORTS ==
===== to_term(Module, Tail, Chunk, Cfg) -> Result =====
Types
<source lang="erlang">
  Module = atom
  Tail = binary()
  Chunk = binary()
  Cfg = cfg()
  Result = 
</source>

===== from_term(Term, Cfg) -> Result =====
Types
<source lang="erlang">
  Term = 
  Cfg = cfg()
  Result = 
</source>

===== ctrl(Ctlr, Cfg) -> Result =====
Types
<source lang="erlang">
  Ctrl = 
  Cfg = cfg()
  Result = cfg()
</source>