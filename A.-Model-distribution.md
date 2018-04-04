### Content 

- [1. Recursive Call of Control Loop](#1-recursive-call-of-control-loop)
- [2. Followers vs Cooperators](#2-followers-versus-cooperators)
- [3. Object Connection](#3-object-connection)
- [Example 1](#example-1--engagement)
- [Example 2](#example-2--marriage)
      
### 1. Recursive Call of Control Loop
       
All models except purely empirical ones are based on theoretical submodels.
The parent class of white box models is class _Theoretical_. Building complexer 
models is supported by implementation of submodels on distributed subdomains.

They are organized in overlapping trees with unique keys. The concept of
conservative leader-follower relationships (authoritarian) is extended by
leader-cooperator relationships (partnership). The differentiation into
leader-follower and leader-cooperator relationships allows the creation of
complex object structures which can coexist in space, time or abstract
contexts, [Figure 1](#figure-1--subdomains-on-classic-tree-structure-extended-by-cooperators)
The preprocesses, tasks and postprocesses on all subdomains are called 
recursively starting with the _root_() subdomain. The code execution 
sequence is shown in [Figure 2](#figure-2--code-excution-sequence-of-root).
 
<br>

                  root                                
                   |                              other leader               
                   |                                 |              
        +------followers------+...........     +-----+ ...                         
        |          |          |          :     |                
        |          |          |          :     |              
        v          v          v          v     v              
    follower1  follower2  follower3   cooperator1                     
        
##### Figure 1 : Subdomains on classic tree structure extended by cooperators

<br>

                              transient or
                            ---iterative----
        ---> pre()         |                ^
       |                   v                |
    ---+---> control() ----o---> task() ----o---> stop
       |                               
        ---> post()
              
##### Figure 2 : Code excution sequence of _root_() 

This structure supports:

- Distributed development of objects derived from the connecting _Base_ class

- Object specialization in "vertical" and "horizontal" direction
    - leader-type objects implementing alternative control of tasks
    - peer-type opjects implementing empirical models (data-driven),
      theoretical models and knowledge objects (e.g. properties of 
      matter)

 - Uniform interface to code execution of objects derived from the
   _Base_ class via public functions
    - pre-process: _pre_() which calls _load_()
    - main task: _task_() which is called by _control_()
    - post-process: _post_() which calls _save_()

 - Recursive modification of local settings on sub-domains, for instance 
   file path or silent mode of all followers. 

The &lowbar;&lowbar;_call_&lowbar;&lowbar;() function calls _pre_(), _control_() and _post_() of 
followers and cooperators recursively. The iterative or transient 
repetition of the _task_() method is controlled by method _control_() 
of the _Loop_ class, [Figure 3](#figure-3--recursive-call-of-pre-control-and-post)

<br>

    leader object
       ^
       |
     --|---------                                 transient or
    | leader()   |                             ---iterative----
    |------------|         ---> pre()         |                ^
    |            |        |                   v                |
    | self.__call__()  ---+---> control() ----o---> task() ----o---> stop
    |            |        |
    |            |         ---> post()
    |            |
    |------------|
    | follower() |
     --|---------
       |-> follower/cooperator.__call__()
       |-> follower/cooperator.__call__()
       :

##### Figure 3 : Recursive call of pre(), control() and post()

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

### 2 Followers versus Cooperators

Leader objects have limited permissions when interacting with cooperators:

 - A follower has a reference to its direct leader and this leader owns an
   array of references to all of its followers. A leader can destroy its
   followers.
 - In an authoritarian relationship communication can be initiated by both the potential leader calling
   _setFollower_() or the potential follower calling _setLeader_().
 - A cooperator keeps its direct leader if invited to the array of
   followers of another leader. The invitation is initiated by the foreign
   leader calling _setCooperator_(). If the leader of the future cooperator
   is _None_, a call of _setFollower_() is identical to _setCooperator_().
 - A leader is not able to destruct a cooperator, but it can call its
   pre-process, task and post-process, it can assign a new file path or
   modify basic settings such as silent mode.
 - A typical cooperator is an object providing properties of matter. It has
   only a pre-process (e.g. loading data) and getter-methods.

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

### 3. Object Connection

The concept is comparable to relationships in or between human groups
with hard "leader-follower" character. Beside such relationships, human
group members may initiate softer "leader-cooperator" associations via
engagement, employment or neighborhood, see 
[Example 1](#example-1--engagement).

During code execution, the connectivity structure can be modified as in
case of a marriage where a new family object is created to which the
spouses are connected as followers. Due to husband's and wife's origin 
from two family objects, their follower relationship to the originating 
families will be converted to cooperator relationships, see 
[Example 2](#example-2--marriage).

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

### Example 1 : Engagement

<br>

             Jensen family                                Christensen family
                  |                                               |
                  |                                               |
       +------followers------+                              +--followers-+
       |          |          |                              |            |
       |          |          |                              |            |
       v          v          v                              v            v
     Henrik     Jytte      Jens                       Sanne            Pia
    (father)   (mother)   (son)                     (daughter)       (mother)

##### Figure 4 : Initial situation, 2 families with 2 independent leaders

<br>

              Jensen family                                Christensen family
                  |                                               |
                  |                                               |
       +------followers------+ .......cooperator.........   +--followers-+
       |          |          |                          :   |            |
       |          |          |                          :   |            |
       v          v          v                          v   v            v
     Henrik     Jytte      Jens <......cooperator...... Sanne            Pia
    (father)   (mother)   (son)                      (daughter)       (mother)

##### Figure 5 : Cooperation between the 2 families, still 2 independent leaders

<br>

    # initial situation (figure 4)
    JensenFamily = Base('jensenFamily')
    Henrik = Base('henrik')
    Jytte = Base('jytte')
    Jens = Base('jens')
    JensenFamily.setFollower([Henrik, Jytte, Jens])

    ChristensenFamily = Base('christensenFamily')
    Sanne = Base('sanne')
    Pia = Base('pia')
    ChristensenFamily.setFollower([Sanne, Pia])

    # engagement of Jens with Sanne (figure 5)
    JensenFamily.setCooperator(Sanne)  # Sanne becomes cooperator ofJens'family
    Sanne.setCooperator(Jens)          # Jens becomes cooperator of Sanne
                                       # Note: Here setCooperator() is
                                       #     identical to setFollower() be-
                                       #     cause object has a already leader
    print(str(JensenFamily))
    print(str(ChristensenFamily))

    JensenFamily()         # calls Sanne's pre(), task(), post() functions once
        # because Sanne is cooperator of the Jensen family. Jens' pre(), task()
        # and post() functions are executed twice because Jens is both
        #   (1) follower of Jensen family who calls him as follower
        #   (2) cooperator of Sanne who is self cooperator of Jensen family
        #       (Jens is called as cooperator of a cooperator)

    ChristensenFamily()                # call Jens' pre(), task(), post() once

    # relationship checks
    b =         JensenFamily.isCooperator('jens')     # b: False
    b =         JensenFamily.isCooperator('sanne')    # b: True
    b =      id(JensenFamily) == id(Jens.leader())    # b: True
    b =      id(JensenFamily) == id(Sanne.leader())   # b: False
    p =         JensenFamily.follower('jens')         # p: not None
    p =         JensenFamily.follower('sanne')        # p: None

    b =    ChristensenFamily.isCooperator('jens')     # b: True
    b =    ChristensenFamily.isCooperator('sanne')    # b: False
    b = id(ChristensenFamily) == id(Jens.leader())    # b: False
    b = id(ChristensenFamily) == id(Sanne.leader())   # b: True
    p =    ChristensenFamily.follower('jens')         # p: None
    p =    ChristensenFamily.follower('sanne')        # p: not None

##### Figure 6 : Code segment - Cooperation between the 2 families, still 2 independent leaders

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

### Example 2 : Marriage

Creation of a new leader (Jensen Junior family) with followship to Jensen 
family (solid line) and cooperation to Christensen family (dotted line).
Jens and Sanne are followers to Jensen Junior family as husband and wife 
(solid line). Also Jens is cooperator to Jensen family as son (dotted 
line) and Sanne is cooperator to Christensen family as daughter (dotted 
line).

<br>

            Jensen family                        Christensen family
                |                                      |
     +----------+----------+-------+    .........+-----+------+
     |          |          |       |    :        |            |
     |          |          x       |    :        x            |
     |          |          :       v    v        :            |
     |          |          :  Jensen Jr. family  :            |
     |          |          :  |               |  :            |
     v          v          v  v               v  v            v
     Henrik     Jytte      Jens               Sanne           Pia
    (father)  (mother)  (son & husband)  (wife & daughter)  (mother)

##### Figure 7 : Marrriage, creation of a new leader (Jensen Junior family)

<br>

    # same initial situation as in example 1 (figure 4)
    JensenFamily = Base('jensenFamily')
    Henrik = Base('henrik')
    Jytte = Base('jytte')
    Jens = Base('jens')
    JensenFamily.setFollower([Henrik, Jytte, Jens])
    ChristensenFamily = Base('christensenFamily')
    Sanne = Base('sanne')
    Pia = Base('pia')
    ChristensenFamily.setFollower([Sanne, Pia])

    # now Jensen and Christensen families release Jens and Sanne from their
    # followships, Jens and Sanne become followers of the new Jensen Junior
    # family and cooperators of Jensen and Christensen families (figure 7)
    JensenJuniorFamily = Base('jensenJuniorFamily')
          JensenFamily.releaseFollower(Jens)
     ChristensenFamily.releaseFollower(Sanne)
    JensenJuniorFamily.setFollower([Jens, Sanne])
          JensenFamily.setCooperator(Jens)
     ChristensenFamily.setCooperator(Sanne)

    # finally, Jensen Junior family becomes follower of Jensen family and
    # cooperator of Christensen family
         JensenFamily.setFollower(JensenJuniorFamily)
    ChristensenFamily.setCooperator(JensenJuniorFamily)

    # hasLeader = JensenJuniorFamily.leader() is not None     # hasLeader: True
    nLevel = JensenJuniorFamily.treeLevel()    # nLevel: 1, directly below root

    # call both leaders
    JensenFamily()
    ChristensenFamily()

    # alternatively, Jensen Jr. family could become a cooperator of both
    # originating families because the Jensen Jr. family can be an independent
    # object without leader
    JensenFamily.releaseFollower(JensenJuniorFamily)
    JensenFamily.setCooperator(JensenJuniorFamily)

    # relationship checks
    hasLeader = JensenJuniorFamily.leader() is not None      # hasLeader: False
    nLevel = JensenJuniorFamily.treeLevel()             # nLevel: 0, top leader

    # call first leader
    JensenFamily()
    
##### Figure 8 : Code segment - Marrriage, creation of a new leader (Jensen Junior family)

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>