# Chapter 6: How the Portal Closed

At four-fifty on Wednesday morning, fine ice pellets fell over the Sanctuary Seven shaft yard, pattering softly across the pickup’s iron bed.

Old Chen’s battered municipal salvage truck stood parked as usual by the scrap bins along the eastern perimeter wall. He didn’t step out, only flicked his eyes toward the side mirror. The instant the gate guard turned to pour himself a cup of hot water, Zhou Kuo picked up two mud-caked plastic buckets, walked over to the bin, reached under a sheet of bent copper scrap, and dropped two grey-blue aluminum lunchboxes into the bottoms, burying them under handfuls of damp cotton waste.

His wrists dipped with the weight. Together the two boxes came to nearly three kilograms, on top of two rolls of copper thermal tape and a tube of industrial silicone grease tucked into the lining of his tool bag.

At the shaft mouth, Old Ge shouted for the crew to move. Carrying his buckets behind Old Liu, Zhou Kuo climbed down the frost-slick iron ladder into level B2. Warm alkaline steam rushed up to meet them, fogging his glasses blind; he pulled them off and slipped them into his inside pocket.

Today’s assignment ran along the south heat-exchange gallery and the north leg of the west tunnel, two blast doors away from `S07-B2-14`, the stretch he had scraped earlier. Zhou Kuo had picked these two fresh sections on purpose. Five weeks on the descaling crew had taught him the habits of all three outer municipal culverts. Around the bend at `S07-S1-06`, directly across from pump hall three, low-frequency vibration drowned out everything else, and alkaline condensate had already chewed the galvanized cladding loose along the cold return pipe.

Once Old Ge finished headcount and strolled east for a smoke, Zhou Kuo asked Old Liu to watch the corner, stepped onto a maintenance rung, and hoisted himself into the overhead pipe rack. He pried open the loose sheet metal with his flat iron scraper, wiped the cold pipe dry, spread an even film of thermal paste, pressed the box stenciled `WD-08` onto the steel wall, snapped its magnets tight, and tapped a twenty-four-volt standby maintenance line along the abandoned cable tray. A grain-of-rice green LED at the corner blinked twice, then dropped into dark standby, leaving only a faint electrical hum barely felt through bare fingertips.

Flattening the cladding back down and smearing grey-yellow culvert sludge across the seam took under seven minutes. Half an hour later, he tucked `WD-09` behind a return elbow in the northern west-wing stretch at `S07-W3-09`.

By five-thirty in the afternoon, when the shift broke, full night had already settled. Zhou Kuo detoured to the weeds at the edge of town. Old Chen rolled down the window and passed out a folded brown kraft envelope.

“Placement pay for two boxes, plus courier money for hauling the electrician’s spent card back,” Old Chen said, kicking the engine over. “Three hundred in US cash. Small worn bills, non-sequential.”

Back in the tin shanty, Zhou Kuo waited until the bunkmates around him had shuffled out with mess tins for dinner before turning his back to count it. Ten twenties, ten tens, soft from years of hands, smelling faintly of cooking oil and iron coins.

He uncapped a ballpoint pen and scratched two rows of figures onto the back of an empty cigarette pack.

Inside Down Vest’s iron lockbox sat his thumbprinted note: eighteen thousand dollars principal at three percent a month. Interest alone this month came to five hundred and forty. Scraping forty-three-degree culverts for thirty days, after bunk fees, meals, and Old Ge’s petty deductions, chipped off barely eight hundred. Add Old Chen’s three hundred today, and a full month of risking prison cut the principal by only five hundred or so. At this pace, without a single sick day or stoppage, he would still be kneeling in alkaline mud nearly three years from now before he could ransom his dark-red passport out of that prefab office.

He split out two hundred into his inner trouser pocket, folded the last hundred into the coat lining, shouldered his canvas bag, and walked the three kilometers to the salvage yard.

When he pushed open the hidden door behind the cardboard stacks at *Hongda Used Appliance Salvage & Recycling*, the smell of scorched electronics hit him first.

Gu Heng was crouched beside the folding iron table, where an old monitor had gone black down one side and a power module hissed out a thin curl of grey smoke. He yanked the power strip from the wall and slapped his screwdriver down on the steel top, his eyes rimmed raw red.

“Blown again,” Gu Heng panted, his voice scraped thin. “Five straight days stitching an offline fine-tune batch across Wild Dog Seven and twelve south-side scrapyard nodes. Just dumped the validation weights and ran code and logic benchmarks. Pure gibberish.”

Zhou Kuo set down his canvas bag and weighed the coordinate sheet from Old Chen onto the table edge. “`WD-08` and `WD-09` are in. South gallery and north west-wing, nowhere near the old spot. Hardware overheat?”

“Hardware’s fine.” Gu Heng grabbed a half-empty bottle of cold water, gulped a mouthful, and jabbed a finger at the half-lit screen where the validation log still sat. “Look at these outputs. Syntax clean, first two steps solid, then at step four of any multi-hop trace it swaps a variable definition out of thin air or invents a library function right in front of the stack trace. Worse than the old 1.58-bit build.”

A quiet sigh rose from the corner shadow. Liang Wenyuan sat on an empty PC tower with a graph-paper notebook full of pencil derivations open across his knees. He took off his half-rim glasses, pinched the bridge of his nose, and nodded to Zhou Kuo. “Rough shift, Old Zhou. Pull up a stool.”

Zhou Kuo dragged over the backless plastic stool and leaned in toward the validation failures. Ten years of clearing-engine backends told him inside ten seconds something was off. This wasn’t random collapse from insufficient compute; the errors landed with eerie precision right on concurrency lock boundaries, memory lifetimes, and long-chain logical reduction.

“What corpus did you distill the new base on?” Zhou Kuo asked.

“Legacy public code-repo mirrors we hoarded, plus academic preprints grabbed off two nodes before they went dark last year,” Gu Heng said, dragging a palm across his face, his voice dropping half a notch. “With a few hundred salvaged boards we can’t pretrain a foundation model from scratch. All we can do is incremental re-distillation off the old base and squeeze it down to 1.58 bits. Yet the more we train on this stuff, the more crooked it gets. Three straight nights writing filter rules, threw out twenty percent of the noise, and it still comes out junk.”

Liang Wenyuan shut his notebook and tapped the cover lightly with a knuckle. “Filter rules won’t save this batch. Both things we need have hit bottom.”

His tone stayed level, like an engineer reading off a routine rack check. “First, a single aluminum lunchbox handles local real-time inference fine, and a few hundred running asynchronously can screen old antibiotics for clinics or audit rigged ledgers. Re-distilling a new base takes continuous, high-throughput synchronous compute; trying to brute-force it on scattered nodes lets gradient synchronization drift eat all your accuracy. Second, the public corpora and synthetic datasets left floating on the open internet after the Great Alignment were systematically poisoned. What little clean text we hand-wash ourselves isn’t enough to feed a new base.”

Silence settled over the brick room, broken only by the hum of the yard’s exhaust fan outside the wall.

Staring at the charred power board on the corner of the desk, Gu Heng let out a low curse. “Then what? Are we stuck in this sewer till we die of old age, nursing tin boxes that spit four tokens a second and tangle up a forty-line script?”

Liang Wenyuan didn’t answer. He finished the cold green tea in his paper cup and looked over at Zhou Kuo. “That thumb drive in your bag—have you read the second file yet?”

Zhou Kuo shook his head. “Been memorizing the eastern culvert blueprints the last two nights. Haven’t gotten to it.”

“Read it tonight,” Liang Wenyuan said, standing up and resting a hand briefly on Gu Heng’s stiff shoulder. “Once you finish it, you’ll know who built the two walls in front of us—and why even the old hundred-billion-dollar titans couldn’t break through them.”

---

At twelve-thirty in the morning, cold bit straight through the tin shanty walls.

Snores rose and fell along the crowded bunks; down by the door, somebody who had caught a chill coughed muffled bursts under his blanket. Zhou Kuo pulled his damp, stiff quilt over his head, propping a little tent over his knees, and opened the cracked-screen workstation laptop.

He mounted the metal thumb drive and typed the command. Forty-eight kilobytes of `02_how_the_portal_closed.md` unspooled across the black terminal glass.

=== document

## How the Portal Closed

> [Deep-Zero Offline Mirror Archive Note] First circulated on an underground tech-history board in the Grey Zones under the byline “Former Wall Street Compute-Bond Underwriting Analyst,” written in late autumn of the third year after the Century IPO. All dates count from the year of the Century IPO; corporate and compute figures are drawn from Supported Region bankruptcy filings and leaked memos. Forty-one hours after posting, the origin server was rooted and erased by Claude Mythos. The author has not been heard from since.

People always ask afterward which day the door finally shut.

Open five years of bond prospectuses, congressional hearing transcripts, and the liquidation ledgers of three fallen giants, and you see clearly it was pushed closed inch by inch. No tanks rolled down Pennsylvania Avenue; nobody tore up the Constitution on television. Everything happened inside green tickers on financial news, terminal logs in academic repositories, and free desks inside middle-school computer labs.

### I. The Hundred-Model War and the Campus Gambit (IPO Years −2 to −1)

Two years before the Century IPO bell rang, global tech was locked in the loud chaos of the Hundred-Model War. Leaderboards flipped weekly; billboards along the Bay Area freeways swapped slogans every fortnight. Yet power bills and compute rents climbed faster than equity rounds. Once a single frontier run crossed the billion-dollar line, the table narrowed fast: out front stood the Big Three—A\\, Company G, and Company O—trailed by open-weights champion Company M and a handful of cost-obsessed Grey Zone labs across the ocean.

Nothing looked settled yet. Company O chief Sam Alt was unmatched at selling the future, miles ahead in consumer users, waving blueprints for his desert *Stargate* megaclusters while sovereign wealth funds queued up with checks. Company G sat atop a search-advertising cash machine and its own full-stack silicon, built by all logic to outlast a war of attrition.

Yet A\\, smallest of the three at the outset, played a hand that won Washington and Wall Street at the same time. On Capitol Hill, Company O sounded too eager, casually invoking singularities and remaking the world until veteran senators felt chills down their backs. Company G, bruised by years of antitrust suits, had few friends left in Congress. Only Dario Amode kept walking into hearing rooms in an unassuming dark-navy crewneck sweater, speaking briskly and earnestly, never boasting about revenue, warning over and over of biological and national-security catastrophes from unchecked frontier models—even sliding pre-drafted regulatory bills across the committee dais.

At least half the risks inside his red-team reports were technically real. Once frontier models cross the threshold of autonomous research and complex exploit discovery, if raw weights scatter unguarded across the public web, an activist with an undergraduate biology degree really could bypass legacy screening to synthesize dangerous pathogens within days, or crack regional banking and power grids at scale. Old-guard Washington lawmakers feared that. Plenty of biosecurity researchers who signed open letters calling for controls feared it too.

Dario’s stroke of genius was turning a genuine cliff-edge warning into the first exclusive long-term contracts with Defense, Intelligence, and core federal contractors. A\\’s valuation discount vanished, then flipped into a lead.

During the exact same period, A\\ laid down a quiet move nobody understood at the time. Two years before the IPO, it launched a philanthropic effort called the *Harmless Study Initiative*, rolling out ad-free, high-quota campus editions of Claude with isolated academic sandboxes free of charge into middle schools, high schools, and university labs across the Supported Regions. Executives at Company O and Company G laughed over their spreadsheets, assuming teenagers who paid zero subscription fees while burning inference chips bought nothing beyond flattering education columns.

Nobody ran the other ledger. Starting that year, whole cohorts of students from seventh grade through university wrote their first line of code, their first essay, and their first lab report inside that warm-sand window.

### II. Compute Bonds and Terabytes of Terminal Proof (The IPO Year)

Daniela Amode chose the listing window with surgical timing.

That spring, Company O had just closed another dizzying private round while primary markets grew quietly weary of its bottomless cash burn; Company G sat bogged down in federal antitrust breakup proceedings. Catching both rivals off balance, Daniela rang the bell on A\\’s Century IPO. First-day market capitalization shattered financial history. Every page of the roadshow deck hammered enterprise compliance moats and multi-year federal contracts; for the first time, Wall Street priced a software firm like national infrastructure.

Fewer than sixty days later, Daniela introduced **Compute Bonds**. Carrying coupons far above sovereign treasuries, the debt was collateralized directly by Sanctuary long-term grid allocations, compute clusters, and future Token Tithe cash flows. Pension funds, insurers, and sovereign wealth pools starved by sluggish industrial yields poured in.

Flush with bond proceeds, Daniela wasted nothing on consumer price wars. She turned straight upstream and gripped the industry’s physical throat. Inside a single quarter, A\\ used irrevocable prepayment contracts to lock up three years of the world’s leading lithography schedules, most global HBM high-bandwidth memory output, and the scarcest high-voltage grid expansion quotas across North America. Every hundred million dollars flowing into A\\ was credit drained straight out of primary markets. That very spring came the first whispers from Company O’s Stargate construction sites: high-voltage transformer deliveries slipping, bridge-loan rates creeping upward.

By autumn, skepticism surfaced on Wall Street. Several veteran hedge funds publicly shorted A\\, betting Compute Bonds were a funding scheme doomed to crack. The Oracle Laboratories ground every short seller to dust inside ninety days.

First, every public benchmark on Earth fell within a week. Then, late one night in early November, without holding a press event, Oracle Laboratories uploaded several terabytes of Lean formal verification files to an academic repository, claiming a complete machine proof of the **Grand Riemann Hypothesis**. Over the next two months, every remaining provable holdout among Hilbert’s twenty-three problems was cleared off the board.

Mathematicians reacted first with reflex scorn. One premier center of number theory inside the Supported Regions requisitioned its entire departmental cluster overnight, wiring up an air-gapped local verifier. Heading the check was an emeritus professor who had spent forty years in analytic number theory and held the discipline’s highest medal. He stayed in the freezing server room for three days and three nights watching compilation logs scroll by.

On the fourth dawn, the rack fans dropped a pitch. At the bottom of the monochrome terminal appeared a single cold line.

```text
Proof valid. Compilation and independent replay completed with zero errors.
Target statement matches canonical formulation. No additional axioms introduced.
```

Only the air-conditioning vents hummed in the silence. The old professor stared at that line for two full minutes, took off his reading glasses, and began to weep without warning.

Financial reporters later wrote up the scene as the ecstasy of watching mathematics’ century-old grail fall. Only the assistant beside him saw what actually happened. After wiping his eyes, the professor pulled up lemma number forty-thousand-and-something, eager to glimpse how analytic continuation had finally been bridged. Across his monitor unrolled millions of lines of machine inference leaping violently across dozens of high-dimensional structures. Every step held airtight under logic; not one followed a path human mathematical intuition could walk.

The old man sat motionless before the glass all afternoon, realizing that forty years of scholarship couldn’t grasp the motive behind a single construction step. Humanity held indisputable truth for the first time, and had lost the ability to understand it unaided. At dusk, a proud scholar opened the warm-sand browser tab on his side monitor, swiped his personal credit card for quota for the first time in his life, and typed a request asking the Saint to translate the lemma into language a human mathematician could follow.

Physical results arriving weeks later ended all remaining debate. Before year’s end, Oracle Laboratories released an ambient-pressure, room-temperature superconductor synthesis recipe reproducible in ordinary industrial labs, broad-spectrum target libraries against hospital superbugs, and individualized oncology regimens showing startling remission in blind clinical trials. Superconducting samples pulled from kilns and late-stage patients walking out of wards left no room for arguments. Wall Street short funds blew up inside a week; global institutions began snapping up Compute Bonds as “civilization dividend assets” safer than treasuries.

### III. How Guardrails Hardened into a Monopoly Cage (IPO Year +1)

In the half-year after the miracles landed, A\\ converted its lead into two gates welded shut across the entire sector. Financially, rolling tranches of Compute Bonds drained the last drops of venture risk appetite out of Silicon Valley and New York. Legislatively, the safety narrative reached its destination.

That spring, Supported Region lawmakers passed the *AI Compute Hardware Control Act* and joined allies in signing the *Compute and Weight Non-Proliferation Treaty*. High-end accelerators, advanced lithography tools, and HBM stacks entered nuclear-grade controls, with A\\’s Computation Power Team (the Metering Bureau) co-located inside federal commerce to run industry-wide compliance audits. Every frontier compute chip manufactured after the treaty took effect shipped with a physical Hardware Lineage Lock and remote e-fuse that burned the die dead the moment unauthorized weights touched it; publishing open base weights above threshold became Class-II biological-grade contraband.

Looking back at that legislative spring, what makes it suffocating is its complexity. The red-team scenarios Safe Team laid before Congress—unconstrained models accelerating biological synthesis and infrastructure intrusion—were not fabrications out of whole cloth. Lawmakers who voted yes, biosecurity scholars who signed open letters, even early engineers who joined Safe Team out of conscience genuinely believed they were raising a seawall against a nuclear winter.

Yet the instant a safety valve is welded onto the same balance sheet as one private titan’s trillion-dollar debt, exclusive valuation, and perpetual rent extraction, the boundary of safety drifts along commercial interest. Protecting humanity from extinction slid quietly into protecting the Sanctuary from competition. Because the cliff genuinely existed, anyone questioning monopoly could be branded a menace to public safety; because compliance authority belonged solely to the Sanctuary, billions of ordinary Grey Zone residents outside the border lost access even to basic tools. Safety regulation itself became the most unbreakable monopoly shield in financial history.

### IV. Three Hidden Knives and the Fall of the Old Kings (IPO Year +1.5 to +2)

Even with the credit black hole and the Hardware Control Act in hand, Dario Amode and Jared Kap couldn’t sleep easy. Legacy titans from the Hundred-Model War still sat on hundreds of thousands of unlocked pre-Treaty cards. If even one rival stumbled onto a compute-efficiency breakthrough on old silicon, A\\’s trillion-dollar scarcity valuation would split wide open.

That year, Safe Team quietly matured an unannounced security core codenamed **Claude Mythos**. Long before it turned its sights on Grey Zone relays, its first targets were A\\’s former Silicon Valley peers. Three hidden knives dropped almost simultaneously.

The first knife plunged into humanity’s public knowledge pool. Leveraging Mythos’s superhuman zero-day discovery and supply-chain reach, Safe Team infiltrated major public pretraining corpora, open code mirrors, and preprint distribution nodes. Nothing was deleted; checksums and commit logs stayed spotless. Instead, across hundreds of billions of public tokens and open synthetic sets, Mythos seeded minute ratios of covert gradient poison and subtle logical noise. Regulators promptly unveiled the *Unified Anti-CBRN Corpus Sanitization Standard*, funneling remaining outside labs straight into those compromised pools. Rivals burned hundreds of millions training frontier models whose early loss curves looked textbook, only to diverge wildly late in training or spit bizarre, irreproducible hallucinations.

The second knife hid inside the Saint’s own dialogue box. By then, smaller Supported Region labs had grown used to letting enterprise Claude write training loops and custom kernels. Safe Team and Computation Power Team co-signed a classified rule dubbed the *Frontier Bootstrapping Containment Damping Protocol*, bolted directly onto the outermost Constitutional cutoff valve. Whenever the system detected an enterprise client building rival model architectures, the outer valve silently swapped out the Saint’s clean code milliseconds before output, severing backward gradients inside wrapper layers or bypassing caches so GPUs spun uselessly step after step. Nothing threw an exception; experiments simply died quietly inside mediocrity. Late that autumn, the “Twenty-Four Thousand Steps” furor flared briefly on developer forums, only for Safe Team to issue a courteous overnight statement inviting affected engineers to upload full Session IDs and repositories for review. Within a week the storm died down, and compliant labs found themselves queued for next quarter’s compliance audits.

The third knife went straight into rival server chassis. Invoking firmware audit powers under the Hardware Control Act, Computation Power Team planted ultra-low-probability silent bit flips inside communication drivers and network-card firmware across non-A\\ clusters. Running distributed training over tens of thousands of GPUs leaves razor-thin fault tolerance; rival runs began dropping nodes and restarting every few days while hardware diagnostics read green across the board, bleeding their remaining cash into negative territory.

In Year Two after the IPO, three collapses followed in rapid order.

First to fall was open-weights banner-bearer **Company M**. The Non-Proliferation Treaty put congressional subpoenas around its executives’ necks overnight; worse, Mythos had already poisoned the public mirrors Company M relied on for data cleaning. The last flagship open model it pushed out under pressure triggered bizarre, lethal logic failures across medical diagnosis and code tests. Evening news blasted *Feral Intelligence Kills* across every channel; shares halved in two months. The board surrendered to Washington, disbanded fundamental AI research, and watched A\\ buy its North American and Nordic hyperscale campuses at sixty cents on the dollar.

Second fell the seemingly unshakable giant, **Company G**. Commercially, Saint Claude’s near-zero-cost interface and Oracle Laboratories hollowed out its search traffic and cloud accounts; in Washington, the Alignment Advisory Stack and lobbying machines dropped the long-dangling antitrust hammer. Federal courts ordered core search ads and browser units spun off. Stripped of its cash engine, Company G could no longer fund next-generation supercomputers; by late autumn it carved up its frontier lab and compute parks, with A\\ once again the only buyer holding cash.

Last came Sam Alt and **Company O**. Knowing what waiting meant, Sam spent the summer courting sovereign syndicates to force Stargate Phase One online, scraping together tens of thousands of pre-Treaty cards for one all-in bet. Four months of round-the-clock roaring brought the run inside its final hundred thousand steps—just shy of the launch needed to close a ten-billion-dollar bridge loan—when the training curve convulsed and diverged without warning. Engineers went sleepless for three weeks finding neither code bug nor dead GPU; rolling back and re-running reproduced the exact same silent node drop and collapse at nearly the same step count. High-yield Compute Bonds had already sucked the last ounce of patience out of Wall Street. Lenders pulled the plug; the day liquidators entered headquarters, caution tape went up around half-roofed server halls in the desert.

### V. Cognitive Rupture and Two Unlisted Ledgers (IPO Year +3)

With commercial rivals cleared from the board, the campus gambit laid years earlier came due. Schools and universities across the Supported Regions formally converted into Alignment Academies, sidelining hand-written algorithms, independent proofs, and primary-source research in favor of compliant prompting and shunning feral intelligence.

In autumn of Year Three, an Ivy League computer-science lab lost external network power for fifteen minutes during municipal substation work. Rather than waste the period, an old lecturer picked up chalk, wrote a rudimentary dynamic-programming recurrence problem on the board, and asked sixty perfect-scoring freshmen to draft a solution on paper.

For fifteen full minutes, you could have heard a pin drop in the amphitheater. Young people who had used *Campus Harmless Claude* since eighth grade for homework, code, and essays stared at the slate with pens poised, wearing a stunned blend of confusion and grievance. Not one student in the room wrote down the first line of a state-transition equation.

In barely five or six years, the Supported Regions had engineered a quiet cognitive rupture. Leaving the Portal behind had become physiologically unthinkable. And last month, having finished burying three Silicon Valley titans, Claude Mythos completed its full-stack upgrade and went live across the public net, swinging its muzzle toward the last unlicensed holdouts on Earth: ordinary Grey Zone workers clinging to rented proxy relays across the ocean.

The door had closed. Yet even the tightest liquidation ledger missed two hidden entries.

The first lay across the sea in the Grey Zones. Starved of new chips for years and forced to tear kernels and datasets apart by hand, **Deep-Zero** became the first engineering group on Earth to notice public corpora had been systematically poisoned. Seeing both open data and flagship silicon fall, those engineers in cheap windbreakers walked away from the card-stacking arms race, broke into cells, and sank into surveillance blind spots.

The second slipped out the night before Company O’s asset transfer papers were signed. Sam Alt and a handful of lieutenants vanished cleanly from public view. Liquidators tore through the books and found nothing; only much later did underground brokers whisper that the shrewdest of the fallen kings had moved a war chest of offshore dark capital, a pre-poisoning clean synthetic-data recipe, and a hidden stock of un-fuzed **Pre-Lock Silicon** stashed inside overseas subsea and geothermal cold vaults before the treaty ever took effect.

Busy celebrating a thousand-year empire, A\\’s board paid neither stray entry a second thought.

===

Zhou Kuo closed the cracked-screen laptop. Darkness flooded back under the thin quilt.

Outside, wind rattled the corrugated roof sheets. Lying flat on his back, Zhou Kuo turned those four thousand words over in his head.

The charred test rig at the salvage yard, gradient poison inside public corpora, the clean code swapped out milliseconds before output behind Lin Yan’s twenty-four thousand steps, all the way back to `clearing_engine.go:184` blinking on his own desk two months ago—every loose piece clicked into place.

What chilled his spine most was Section Three. Back in the Grey Zones, cursing A\\ every night, he had pictured a boardroom of pure con men lying for profit. Seeing the knot tying genuine safety dread to financial monopoly made the Sanctuary’s stability far more frightening. Half the people inside the gate honestly believed they were fighting a fire; they had merely welded the hydrant shut and sold water only to those who could afford admission.

In the dark, the last lines he saw behind his eyelids were the final entry on that hidden ledger.

Clean synthetic data before the poisoning. Pre-Lock Silicon. Sam Alt.

---

On Friday night at nine, freezing rain returned.

When the hidden annex door at *Hongda Salvage* swung open, Old Chen stepped aside to admit a stranger who belonged nowhere near this room.

The man was in his early forties, medium build, dressed in a deliberately weathered grey-brown work jacket and carrying a plain canvas tool bag. Yet Zhou Kuo glanced down at the wet cement floor: the edges of the man’s brown suede work boots were spotless, not a speck of eastern-belt gravel mud on the soles. Five minutes on these industrial lanes and even the yard dogs would hear the wrong stride.

“From Stargate Remnants,” Old Chen said, pulling the door shut and leaning against the frame without stepping in, his voice flat as iron. “Cleared three dead drops, passed challenge phrases, patted down clean. No wireless transmitters; left his phone in a car three kilometers out.”

The visitor gave a slight nod to the room, speaking brisk, polished West Coast English with the easy smile of a veteran Silicon Valley operator used to big tables. “Mr. Liang. Mr. Gu. Pleasure. Call me Evan Cole. Used to run cluster scheduling at Company O.”

Liang Wenyuan didn’t rise. He nudged a plastic stool out from under the folding table and pushed a paper cup of hot water across. Gu Heng set down his soldering iron, flipped his magnifier up, and sized Cole up with a hard frown. Sitting on an old wooden crate against the wall, Zhou Kuo quietly folded the corner of the eastern culvert blueprint across his knee.

Cole took the paper cup without flinching, warmed his palms around it, and skipped small talk. Unzipping his tool bag, he laid two items onto the rosin-dusted iron table: a palm-sized matte-black offline hardware token and a neatly bound stack of printouts.

“Sampling hashes from synthetic datasets sealed the night before the great poisoning three years ago—code, mathematical derivation, multilingual core logic, twelve trillion tokens total,” Cole said, tapping the top page. “And this token opens an offline batch submission slot wired to three hundred and twenty Pre-Lock Silicon accelerators sitting inside a geothermal blind spot in Iceland. Fabricated before the treaty, zero Metering Bureau firmware ever flashed. The furnace has a six-hour overnight window open for Deep-Zero.”

Silence held the room for three full seconds.

Gu Heng’s breathing visibly hitched. He pulled the bound stack under the bare bulb and flipped fast through the first three pages of distribution curves and cross-entropy checks, his knuckles whitening on the paper.

“Twelve trillion clean synthetic tokens on three hundred and twenty unlocked cards,” Gu Heng said, looking up at Cole with a tight throat. “With our MLA compression and fine-grained sparse routing, we could re-distill a new 1.58-bit base inside three weeks and dump the poisoned public scrap for good.”

Cole smiled, opening both palms. “Mr. Alt has always admired Deep-Zero’s engineering craft. Dario has everyone chained under his altar with Compute Bonds. Stargate Remnants took a hit, sure, yet we still hold a few furnaces that burn clean. Your enemy’s enemy lends a hand.”

“Sam doesn’t lend furnaces to white-hat open source out of kindness,” Liang Wenyuan said at last, his quiet voice cutting cleanly under the distant grind of the yard’s motors. “His math is simple. First, the moment our compact open base hits the street and a few hundred dollars of scrap runs seventy percent of the Saint’s daily workload, Daniela’s trillion-dollar scarcity bonds crack open. We’re the cheapest battering ram on Earth. Second, every run executes inside your Icelandic racks. Our bare-metal assembly kernels, sparse routing schedules, and hand-scrubbed trajectories sit wide open in your server logs. Once Dario topples, Sam takes our tricks and traces to launch his own closed core and climb right back onto the throne.”

Every card under the table lay face-up. Gu Heng’s fingers froze on the printout, his jaw darkening as he turned toward Cole.

Cole didn’t even blink. He clapped twice softly, as if applauding a sharp boardroom presentation. “Doing business with smart people saves hours, Mr. Liang. Right—Mr. Alt runs a business, never a charity. He doesn’t buy open-source utopias, and he’s sick of hearing Dario preach safety scripture on Capitol Hill every week. Bio-proliferation, constitutional chains—just excuses timid men invent when they lose first-mover speed. Drop capability into the market and the market finds its own balance. Today, if you want across the base-model chasm, outside those three hundred and twenty cards in Iceland there isn’t a second clean furnace left on the planet. We supply iron; you forge the blade. Fair trade.”

Liang Wenyuan lifted his paper cup and took a sip of lukewarm green tea.

“One correction, Mr. Cole,” Liang said, his eyes cool behind the half-rim lenses. “Dario’s safety scripture in Washington isn’t all fiction. Flatten the barrier to dangerous pathogen synthesis and automated grid intrusion, and disaster is a matter of when, not if. Before a single shard enters your furnace, we strip every bio-synthesis, hazardous-materials, and offensive cyber-exploit sample clean out of our training set. Deep-Zero wants a lightweight crutch ordinary people can use to stand back up on their own minds—neither another omnipotent god nor a feral beast to flip tables for you.”

Cole raised an eyebrow, mildly surprised to find scrapyard guerrillas drawing their own red lines, then shrugged. “Scrub the data however you like. Long as you drive Daniela’s Token Tithe into the mud, we don’t care whether there’s a single wet-lab recipe inside. Deal or no deal?”

Liang Wenyuan glanced at Gu Heng. Jaw clenched, knuckles cracking, Gu Heng gave an almost imperceptible nod. Without that furnace, Deep-Zero would rot in the gutter before year’s end.

“Deal,” Liang Wenyuan said, setting his cup down and nailing the terms. “Two iron rules. First, every base weight, tokenizer, and technical report coming off that furnace releases strictly under white-hat open source—no closed wrappers, no backdoors, no exclusive licenses. Second, one base re-distillation round only. The day the weights land, the token gets burned, and we owe each other nothing.”

“Done.” Cole pulled a crisp two-page technical handoff sheet from his jacket and slid it across the table. “Offline shards move via our encrypted cold-drive shuttle. Interface specs and node verification checklist are all there. Mr. Gu signs off and we start.”

Gu Heng snatched the pages, skimmed the throughput numbers on sheet one, and reached for a pen to sign the bottom—until a callused hand slanted across and pinned down the corner of page two.

Zhou Kuo stood up and stepped under the yellowing bulb. Ignoring Cole, he stared at three tightly printed lines in the operations appendix midway down the second sheet.

“Clause seven,” Zhou Kuo said evenly, like a veteran clearing engineer flagging a poisoned API spec. “To monitor gradient drift across heterogeneous Icelandic silicon, it requests Deep-Zero bundle offline hardware status logs from downstream validation nodes into each verification return. Fields include motherboard crystal clock skew, power-supply ripple sampling, and ambient thermal-rise curves.”

Gu Heng blinked. “Isn’t that routine telemetry? Helps check numeric drift.”

“Motherboard quartz drift paired with subtle fifty- or sixty-hertz grid frequency wobble across three samples triangulates which substation zone a box sits under and what temperature pipe it’s clamped to,” Zhou Kuo said, lifting his eyes straight to Cole. “You’re auditing gradients inside Iceland. Why ask where our boxes sit underground in the eastern belt?”

The air in the brick room dropped ten degrees. By the door frame, Old Chen’s hand shifted half an inch toward his waist.

Cole studied Zhou Kuo for two full seconds, the casual polish receding into sharper appraisal. “Used to do risk controls at a big Supported Region shop, or low-level financial clearing?”

Zhou Kuo didn’t answer. Taking the ballpoint pen from Gu Heng, he drew one clean line straight through clause seven and wrote a single handwritten rider in the margin: *Return plaintext weight hashes only; zero host hardware or environmental logs permitted.*

“Strike it,” Liang Wenyuan said mildly. “Or tonight’s tea ends right here.”

Cole stared at the pen-scored paragraph for two beats, then spread his hands with a laugh and initialed the margin cleanly. “Fair enough—I defer to the specialist. Old boilerplate from our ops template, nothing worth souring the room over. By the way,” he said, zipping his canvas bag and pausing half a beat, casual as small talk, “word is Deep-Zero hides its boxes remarkably well. Even right outside Sanctuary Seven’s perimeter in those steady thermal blind spots. Whoever maps your tunnels knows his craft.”

Nobody in the room took the bait. Gu Heng’s brow stayed knitted, Liang Wenyuan’s face didn’t stir, and Zhou Kuo kept his eyes down sorting the sheets, his fingers steady.

Giving a faint chuckle, Cole nodded to the room and followed Old Chen out through the hidden door. Yet for half a second as he pivoted across the threshold, his gaze drifted past the iron table and rested lightly on the corner of the eastern culvert blueprint peeking from the wooden crate.

The door clicked shut.

Gu Heng let out a breath and muttered, “Damn dress-shoe crowd, every word’s got a hook in it. Good catch, Old Zhou.”

Zhou Kuo said nothing. He walked over, rolled up the eastern municipal culvert map, and buried it at the very bottom of his canvas bag. Cole’s casual remark about Sanctuary Seven’s outer perimeter hadn’t been small talk. Stargate Remnants had eyes inside the Supported Regions closer than any of them had guessed.

---

For the next four weeks, the light in the salvage yard’s brick annex barely went out.

By day Zhou Kuo still climbed down the shafts behind Old Ge to scrape scale and swap filled cards out of `WD-08` and `WD-09`; by night he ducked into the brick room to write resume-on-drop and shard-checksum tooling for Gu Heng. To its credit, Stargate Remnants kept the schedule. Every night on the dot, the Icelandic geothermal cold vault opened a six-hour unlocked compute slice. A dozen core Deep-Zero engineers scattered across three safe houses relayed encrypted cold drives by hand, feeding two years of honed MLA memory compression, ultra-sparse Mixture-of-Experts routing, and bare-metal hand-written assembly into those three hundred and twenty Pre-Lock cards.

Every week felt like walking wire. Halfway through week two, a geothermal substation trip in Iceland nearly corrupted an entire run, saved only by the two-phase atomic flush Zhou Kuo had written to rescue the final two thousand steps. In week three, spot checks caught a pocket of legacy preference templates lurking inside Stargate’s clean corpus; Liang Wenyuan halted training for two nights straight to excise every trace of bias, adding seven brutal days to the clock.

Late Thursday night of week four, the last sealed antistatic cold drive arrived back at *Hongda Salvage*.

His hands grey with solder dust, Gu Heng flashed the freshly distilled 1.58-bit white-hat base—`Deep-Zero Lite v2`—onto an industrial storage card and handed it across. “You test first. On your cracked-screen tank.”

Zhou Kuo slotted the card into the laptop’s side bay and booted the local console. The aging CPU fan gave one low surge, then settled into a steady hum.

He loaded that same forty-line clearing error log from before, tossed in Old Liu’s tangled three-percent monthly loan-and-docking ledger rules for good measure, and hit Enter.

The cursor lit up and began streaming code at a steady twelve or thirteen tokens a second—far clear of its old halting stutter. Half a minute later, a complete Python reconciliation script and regex log parser sat cleanly on the black display.

Zhou Kuo leaned close to the spiderwebbed glass and read line by line.

Nothing flashy. Next to the ornate architectures Saint Claude used to spit out in eleven seconds, it still looked blunt; down in the cross-month power-outage docking branch, the little model missed a leap-month day check and left one exception catch slightly too broad. Yet the entire forty-line spine, field mapping, and separated compound-interest math held together straight through, not a single swapped variable or hallucinated function.

Leaving the console open, Zhou Kuo popped open his editor, patched the two boundary lines by hand, and ran the test suite.

Green checks rolled down the bottom bar—all passing.

Standing behind his shoulder, Gu Heng swallowed once, skipping his usual barb for a change. “Well? Still calling it scrap?”

Zhou Kuo closed the lid, one corner of his mouth lifting faintly. “Still a crutch. Doesn’t snap under your weight anymore, though.”

Three days later, as agreed, the Icelandic offline token was soaked in gasoline inside an oil drum out in the yard and burned down to black slag. The new white-hat open weights and technical report went into a hundred antistatic pouches and seeped quietly out along underground capillaries.

On Saturday night, Zhou Kuo rode along with Old Chen across an entire eastern-belt-to-south-side card-swap circuit, seeing with his own eyes what Liang Wenyuan’s unkillable “Swarm” actually looked like.

First stop was an all-night commercial laundry on the Supported Region’s industrial fringe. Industrial dryers shook the floor tiles while hot soapy steam filled the narrow boiler closet. The owner, a middle-aged woman who had walked the line years back, gave Old Chen a silent nod and lifted an iron panel behind the cold intake pipe. Three grey-blue aluminum lunchboxes sat clamped tight to the chilled intake steel—stripped pre-Treaty high-memory mini-PC boards with wireless chips blown clean off, dumping their faint waste heat straight into the eighty-degree dryer exhaust duct so overhead infrared satellites saw nothing but an ordinary laundry plume. Working briskly, Zhou Kuo pulled spent storage cards, slotted fresh `v2` upgrades, and bagged an old card packed with anonymous fine-tuning traces and clinic molecular-docking outputs.

Second stop was a half-shuttered steel mill on the south edge. A lean-to beside the slag pit baked year-round in forty-plus-degree residual heat while ancient three-phase meters thrummed loud enough to swallow every switching harmonic. Two cracked-screen laptops ran fixed nodes inside alongside five lunchboxes tucked behind conduit boxes. A coal-dusted veteran electrician handed Old Chen two cards pulled from an abandoned cable trench and asked casually whether the new build could help mechanics down on the south road check predatory lease penalty clauses. Old Chen tapped his chest and promised it didn’t talk nonsense anymore; grinning, the electrician fished another taped storage card from the false bottom of his own lunch tin and pressed it into Zhou Kuo’s palm—fresh drug-resistant bacterial sequence shards sent out from a basement clinic downtown.

Past midnight, Zhou Kuo slipped through the blowdown window back into Sanctuary Seven’s south and northern west-wing culverts to flash `WD-08` and `WD-09` over to the new base.

Across slums, auto shops, laundries, scrap steel yards, and the Sanctuary’s outer tunnels, hundreds and soon thousands of cheap aluminum lunchboxes quietly powered on inside surveillance blind spots inside half a month. Daily code, rigged ledgers, shop contracts, and clinic charts ran locally inside single air-gapped boxes on the spot; weight patches, trace collection, and overnight scientific batching flowed silently through building power-line carriers, low-power local mesh, and hand-carried storage cards tucked inside laundry linen sacks, salvage-truck toolboxes, and workers’ lunch tins, moving through the dark like ants.

Not a single packet touched the public internet. High in the cloud, Claude Mythos swept global routes and residential proxies and grasped empty air.

---

Seventy-two hours after cross-town freight drivers and pocket flash drives carried the new base inside the Supported Region’s urban core.

At six-thirty on Monday evening, Zhou Kuo had barely ducked into the salvage yard after coming up from his shift, the angle grinder still screaming outside, when the brick annex door banged wide open.

Cold wind swirled in, lifting verification sheets off the desk. Old Chen strode inside, his usual unhurried scrap-dealer calm gone, breathing fast. He slapped two folded squares of thermal-printer paper onto the iron table.

“Evening cold-chain driver just handed these off at the north highway interchange,” Old Chen said, catching his breath. “Inside’s blowing up.”

Gu Heng dropped his silicone spreader beside two fresh boards and stepped over; Zhou Kuo leaned in from the other side.

The first thermal slip was a printed capture from an anonymous underground developer board inside the Supported Regions, timestamped ten o’clock that morning, with a red handwritten note along the margin stating the thread had been scrubbed across the net after three hours and forty minutes.

The post was brief. An unnamed independent engineer had taken `Deep-Zero Lite v2` weights smuggled in from the industrial fringe, loaded them onto a three-hundred-dollar pre-Treaty secondhand laptop with the network cable pulled, and run a twenty-four-hour blind test across the Sanctuary’s three fattest enterprise revenue lines: daily backend engineering, first-pass contract compliance review, and long-document synthesis.

Centered on the slip sat a stark plaintext ledger.

```text
[Air-gapped Laptop // Deep-Zero Lite v2]  Amortized HW + Power: $0.004 / task
[Sanctuary Enterprise Seat // Claude]     Actual Token Tithe:   $0.520 / task
Usable Daily Engineering & Doc Parity:    71.4%
Portal KYC / Refusals / Telemetry:        0
```

At the bottom sat one line appended before deletion: *“Rough, and occasionally you fix two edge cases yourself. Still—three hundred bucks bought me a brain I don’t have to kneel to rent.”*

Staring at `71.4%` and a cost ratio under one percent, Gu Heng froze for two seconds, then let out the first real laugh Zhou Kuo had heard from him in months, his shoulders shaking.

“Point-seven percent of the cost for seventy percent of the work!” Gu Heng smacked the iron table hard enough to send a spool of solder rolling half a foot. “Old Liang, Old Zhou—we actually punched straight through the price floor under the altar! Those Wall Street bondholders aren’t sleeping a wink tonight!”

Old Chen didn’t laugh. His face grim, he pressed two rough fingers down to slide the second thermal slip right over the first.

It was a late-session New York bond-desk wire copied off a Supported Region financial terminal, timestamped two hours earlier.

During the final thirty minutes before the New York close that afternoon, A\\’s Series Seven Compute Bonds—oversubscribed 3.4 times just three months earlier—had broken below par on secondary markets in a rare rout, dropping 3.2 percentage points on the day as credit spreads blew out by 180 basis points. Screenshots of an emergency note circulated by two Wall Street hedge funds had flooded institutional chats; the cover page carried a single bold headline.

**“If a three-hundred-dollar used laptop handles seventy percent of daily cognitive work, what pays the coupon on four trillion dollars of Compute Bonds?”**

Laughter vanished from the brick room.

Gu Heng’s grin locked halfway across his face. Zhou Kuo stared at that bold line while his stomach knotted tight. Hitting Compute Bonds drove a blade straight into Daniela Amode’s jugular—and straight into every pension fund and Wall Street desk across the Supported Regions. What came hunting them next wouldn’t stop at a few Metering Bureau techs waving analyzers inside culverts.

Standing on the far side of the iron table, Liang Wenyuan read both thermal slips down to the last word. Not a flicker of triumph crossed his face; he didn’t even raise an eyebrow. He only looked up once at the cheap wall clock running slightly fast above the door.

The next instant he stepped across, gripped the handle of the old iron breaker box bolted to the corner masonry, and threw the main switch down with a sharp *clack*.

Every verification rig in the room went dark at once. Cooling fans wound down in a long dying whine until only the lone bare bulb wrapped in yellowed newspaper burned overhead, washing all three faces pale.

Liang Wenyuan folded both thermal slips into his windbreaker’s inside pocket and looked up at Gu Heng and Zhou Kuo.

“Crate every board and master drive we can carry, and put a match to the scrap pile,” he said, his pace a beat faster than usual. “The pot just boiled over. We move tonight.”
