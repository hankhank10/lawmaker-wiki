# International Treaties

A **treaty** is an agreement between *countries*, not between parties. A country founds a treaty from a fixed list of **treaty articles**, other countries join, and for as long as a country is a member it is bound: its parties can no longer propose moving a **locked law** to an option the treaty forbids, and the country **embargoes** any country the treaty names, which costs part of its GDP. A [debt relief treaty](#debt-relief) works differently: its members send their Foreign Aid to a country the treaty names.

Treaties are free to found, join and leave: there is **no Political Power cost and no cooldown**. The price is the promise itself.

!!! note "Treaties are not blocs"
    [International blocs](communication.md#international-blocs) are alliances of *parties* with shared goals. Treaties are agreements between *countries*, decided by whoever holds the country's treaty power, and they bind the country's laws. The two features are independent.

## Who decides: the treaty power

Founding, joining, leaving, inviting, answering invitations, removing members, [handing over the founder role](#founder-and-dissolution) and dissolving or editing a treaty are all acts of whoever holds the constitutional power **Ratify Foreign Treaties**. Unlike most powers in the [constitution](constitution.md), it is **always held by a single office**: a cabinet position, an elected office such as a presidency, or the monarchy. It can never sit with a legislature or the bureaucrats, and a constitutional change that tries to put it there is refused.

Only the party holding that office makes treaty decisions for the country; other players in the country can watch but not act. A monarch holding the power acts freely: treaty acts cause no [constitutional crisis](monarchy.md) and add nothing to autocracy scores. If the office changes hands, so does the decision, including any invitation still waiting. If the office is vacant, including when its party has disbanded or the holder's player has gone, nobody can act for the country until it has a new holder, though the country stays bound by its treaties and can still be invited. The same goes while a revolutionary [council](revolution.md#the-council) rules. A [founder](#founder-and-dissolution) that goes too long with nobody able to act loses that role.

## Open and closed treaties

Every treaty is either **open** or **closed**, chosen when it is founded and **fixed for good**. To switch, dissolve the treaty and found a new one.

| Kind | How a country joins |
| --- | --- |
| **Open** | Any eligible country that meets every treaty article joins on its own, straight away. |
| **Closed** | Only by **accepting an invitation** from the treaty's founder. The founder, or a later one, can [remove it](#removing-a-member). |

Draft countries and countries paused by the game's administrators cannot take part; private countries can.

## Founding a treaty

A treaty has a name, an optional description (its preamble) stating its purpose, an open or closed setting, and **1 to 20 treaty articles**. Only the treaty power holder can found one, but anyone with a party in the country can help write it as a shared public draft, which the holder can take up and edit as their own.

The founding country has to meet **its own terms**: its current laws must satisfy every article and it must have no [open bill](#open-bills-block-joining) that would breach one. It then becomes the first member and the **founder**.

Articles are written once and **can never be changed**. To change the terms, found a new treaty; only the [description](#changing-the-description) and logo can change. (Laws have articles too, so this manual always says *treaty articles* for these.)

### Treaty logo

A treaty can have an optional SVG **logo**, set when it is founded and changeable later by whoever holds the founder country's treaty power. Moderators can remove logos that break the rules.

## Treaty articles

There are three kinds: the law lock, the embargo and debt relief. Law locks and embargoes can be mixed freely, up to 20 in total. A debt relief article must be a treaty's only article.

### Locked laws

A law lock names one **law** and the **options the treaty allows** for it. For example, a treaty might lock *Minimum Wage Policy* so it must be *Basic minimum wage* or *High living wage*, ruling out *No minimum wage*. A lock must forbid at least one option, and a treaty can lock each law only once.

While your country is a member, **its parties cannot propose moving a locked law to a forbidden option**. Such a bill is refused when you save it or put it to the vote, and a draft written before your country joined cannot be opened for a vote until you edit the locked option out.

If a country belongs to **several treaties** locking the same law, only the options **every one of them allows** stay open. Locks restrict only *bills that change a law*: they don't touch [constitutional changes](constitution.md) or [executive actions](executive-actions.md), and they never bind another country's laws.

### Embargoes

An **embargo** article names **one country**, the **target**. Every member of the treaty embargoes the target for as long as it stays a member. An embargo restricts no law: it is an economic commitment that costs **both sides**.

- **The target loses GDP**, more the bigger the combined economies of the countries embargoing it.
- **Each embargoer loses GDP too**, more the bigger the target's economy is. Embargoing a large economy is expensive; a small one is cheap.
- **No country loses more than 75% of its GDP** to embargoes, and it is usually far less.

The formula, a worked example and the knock-on effects are in [Economy: Embargoes](economy.md#embargoes). A treaty cannot embargo its own founder, and can name each country only once.

**The target cannot join.** A country cannot found, join or accept an invitation to a treaty that embargoes it. The founder can still send it an invitation, but it can only read why it cannot accept.

**The cost is never a barrier.** Nothing stops you joining a treaty because it is expensive; the cost is the point. Instead, the treaty builder and treaty page show an **Economic impact** estimate ("Joining would cost your country about N% of its GDP") and the estimated loss for each target. It is labelled *about* because world GDP shares move every month. There is no notification to a target that it has been embargoed, so it finds out on its Economy page.

!!! tip "Founding an embargo treaty"
    - **Check the numbers first.** A treaty aimed at a big economy is expensive to belong to and hard to recruit for.
    - **More members hurt the target more**, while each member's own cost depends only on the size of the countries it embargoes.
    - **Leaving is free and instant.** A member's economy recovers immediately, so the treaty only holds while its members judge the cost worth paying.
    - **Overlaps add nothing.** If two of your treaties embargo the same country, it is counted once.

### Debt relief

A **debt relief** treaty names one **recipient** country that its members help financially. Any country with a working economy can be named, in debt or not. The recipient is never a member and doesn't have to agree.

On the 1st of each game month, every member sends the recipient **one twelfth of its annual Foreign Aid budget**. The money pays down the recipient's debt, and anything beyond that becomes a reserve. It arrives before the monthly [IMF](economy.md#imf-intervention) check, so it can keep the recipient out of a programme or get it out sooner.

- **Joining costs nothing extra.** You pay for your Foreign Aid budget either way; the treaty decides where it goes.
- **To give more, pass a budget with more Foreign Aid.** There is no separate pledge, so signing the treaty and funding it can fall to different parties. Cut the budget and the contribution falls with it. With no Foreign Aid budget you can still be a member, but you send nothing.
- **The IMF matches contributions**, dollar for dollar, while the recipient is under its programme with debt above **100% of GDP**. It never pays more than it takes to bring debt down to 100%, counting members' money first, so matching stops there even though the programme carries on. Members' own contributions aren't limited.
- **A country can be in only one debt relief treaty**, and cannot found or join one while under an IMF programme. A member that enters a programme is **removed**, and must join again itself after it ends.

Several treaties can help the same country, and the IMF matches them all within the same limit. A treaty carries on after the recipient recovers, until it is dissolved, its last member leaves or the recipient is removed from the game. Being helped doesn't relax the [IMF's budget rules](economy.md#imf-intervention).

!!! example "Example"
    Members with Foreign Aid budgets of $12bn and $24bn a year send $3bn a month between them. If the recipient is under an IMF programme with debt of 180% of GDP, the IMF adds $3bn, so it receives $6bn. Once its debt is down to 100%, it receives $3bn.

## Compliance

A country **complies** with a treaty when its laws sit inside the allowed options of every law lock and it is not the target of any of the treaty's embargoes. [Debt relief](#debt-relief) treaties have their own conditions instead. Compliance is checked whenever a country wants to found, join or accept, and the treaty page shows a checklist of what you would have to change.

### Open bills block joining

Compliance also looks at your country's **open bills**. If any bill that is open for voting, or has closed but not yet been counted, would move a locked law to a forbidden option, your country **cannot found, join or accept** until that bill is decided or withdrawn. The treaty never freezes the bill; it simply waits.

That means any party can delay its country's accession by opening a breaching bill, so watch what your rivals are proposing when you are trying to join.

## Joining and invitations

On an **open** treaty the holder simply joins if the country complies. On a **closed** one, the treaty's founder sends an **invitation** and the holder accepts it. Either way your country is bound the moment it becomes a member.

The founder can invite any eligible non-member, on open or closed treaties, and can withdraw the invitation at any time. **Compliance isn't required to be invited**, and the invitee can see which laws it would have to change first. An invitation **expires after 90 game days**, or sooner if the treaty is dissolved. The invited country can accept (only while it complies; a refused accept leaves the invitation pending so you can fix the problem and come back) or decline, optionally with a reason the inviter sees.

## Leaving

The treaty power holder can **leave any treaty at any time**, with no cost, cooldown or approval. Every locked law is free again immediately and any embargo stops costing you at once. Leaving is no way round the rules: to rejoin, you must meet the treaty's terms again.

## Removing a member

The founder of a **closed** treaty can remove any other member, including a former founder once the role has [passed on](#founder-and-dissolution). Removal is free and immediate, and needs nobody's consent. Open treaties have no removal, since a removed country could simply join again.

The removed country is released exactly as if it had left: its locked laws are free, its embargoes under the treaty end, its debt relief contributions stop and it loses the treaty chat. No laws are changed back, and aid already paid stays paid. It can be invited again. Removal is a public act: it makes the news in the removed country.

So accepting an invitation to a closed treaty means staying **for as long as the founder wants you**, whoever the founder is by then. That allows temporary guests, but don't plan on a membership you can't keep.

## Changing the description

The founder of an open or closed treaty can change its description at no cost, but the new text goes live only once a **moderator approves it**. As with [party details](parties.md#changing-your-name-slogan-or-description), fixing typos is fine, while a substantive rewrite should read like a real announcement made in character. The name, treaty articles and open or closed setting never change.

A treaty can have **one request waiting** at a time: sending another replaces it. A waiting request is dropped if the founder role passes to another country or the treaty ends.

## Founder and dissolution

The **founder** is the member that runs the treaty. It alone can send invitations, [remove members](#removing-a-member) from a closed treaty, change the [description](#changing-the-description) and logo, hand over the role and dissolve the treaty. The founder cannot be removed while it holds the role.

**Handing it over.** In an open or closed treaty, the founder can make another member the founder, free and immediately. That member needs someone able to act: a treaty power held by a player's party or monarch, and no council in charge. It doesn't have to agree. The old founder stays an ordinary member, so the new founder can remove it from a closed treaty. Pending invitations stay open, and the new founder can withdraw them. Handing the role on at agreed times is how you run a **rotating presidency**, but nothing in the game makes a founder pass it on.

**If the founder country goes.** If it leaves, is removed automatically (see [Breach](#breach)) or is deleted from the game, the role passes at once to the **longest-standing member that can act**. If none can, it goes to the longest-standing member.

**If only the party or player goes.** If the founder's party disbands or its player leaves the game but the country remains, that country stays founder and the office's next holder takes over. But if nobody has been able to act for it for **90 game days**, whether through a vacancy, a council or anything else, the role passes to the longest-standing other member that can act. The old founder stays a member. If no other member can act, the role stays put until someone can.

A treaty ends when **the founder dissolves it** (every member leaves at once, every lock and embargo ends and pending invitations are withdrawn) or when **the last member leaves**. A debt relief treaty also ends if its recipient is removed from the game. Dissolved treaties stay on record, and the name becomes free for a new one.

## Treaty chat

Every treaty has its own [group chat](communication.md#group-chats) for **the treaty power holder of each member country**, the party that decides that country's treaty business, so members can negotiate amendments, invitations and breaches without leaving the game. In a [debt relief](#debt-relief) treaty the recipient's holder has a seat too, to ask for more and argue with members who think of leaving, but it cannot change the treaty, invite or remove anyone. Other parties in a member country are not in it and are never notified by it. If you want a say in what your country does in a treaty, talk to your holder or bargain for the power itself. A monarch who holds the power reads the chat as the Crown.

The seat follows the office. When the power changes hands, the new holder gets the chat and the old one loses it, and a country whose treaty office is vacant has nobody in the chat until it is filled. A new holder, like a newly joined country, can't read earlier messages. When a country leaves or is removed, or the treaty is dissolved, it loses access, and messages sent in a dissolved treaty's chat can no longer be opened.

## Breach

Members must always comply, and the machinery guarantees it: an ordinary bill cannot move a locked law. The one route around that is a [Supreme Court](supreme-court.md) ruling. If the court orders a law changed to an option a treaty forbids, the country is **removed from that treaty immediately**, with no grace period. It can rejoin as soon as its laws comply again. The other automatic removal is from a [debt relief](#debt-relief) treaty, when a member enters an IMF programme.

## Tips

!!! tip "Mind who holds a closed treaty"
    The founder can remove you without warning, and can hand the role to any member able to act. Judge every possible founder before you build your plans around a membership. If you hand the role on, remember that the new founder can remove you.

!!! tip "Read the whole checklist before you commit"
    A treaty binds your law-making for as long as you're a member. Look at every locked law and ask whether your party (and your rivals) will want to move it. Leaving is free, but only whoever holds the treaty power can do it, and that may not be your party.

!!! tip "The court can end a membership"
    A successful [Supreme Court](supreme-court.md) appeal against a locked law removes the country from the treaty the moment it lands, so opponents of a treaty have a way out that no vote can block.

!!! tip "Own the power, own the treaties"
    A party that holds the treaty power decides the country's foreign commitments, so it is worth bargaining for in [government formation](cabinet.md) and [constitutional changes](constitution.md).

## Next steps

- [Constitution](constitution.md): the treaty power and how powers are assigned.
- [Legislation & Voting](legislation.md): the proposals that locked laws restrict.
- [The Supreme Court](supreme-court.md): court orders, and how they can end a membership.
