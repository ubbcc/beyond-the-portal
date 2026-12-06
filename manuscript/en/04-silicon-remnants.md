# Chapter 4: Silicon Remnants

Three levels below headquarters, inside a windowless tiered control hall, a curved dark display half the height of the wall hung dead ahead.

On the street, people privately called this arm of Computation Power Team the Metering Bureau. Across the dark-grey grid map of the Supported Regions, load curves from dozens of high-voltage substations rose and fell in steady unison, while eighteen-degree chilled air carrying a faint tang of ozone and cold server cabinetry drifted quietly through the hall.

Near midnight on Saturday, an orange-red dot flared along the edge of the western industrial belt.

It was a cold-storage warehouse decommissioned three years earlier. According to municipal records, its refrigeration compressors had long since been stripped out, yet over the past forty minutes the pad-mounted transformer outside had been leaking starkly regular high-frequency switching harmonics, its power-factor ripple matching the cadence of large-scale matrix inference down to the beat. A low-Earth-orbit infrared satellite had just completed a confirmation pass: against the minus-three-degree night sky, an exhaust duct disguised as a kitchen grease flue on the north wall was venting a forty-plus-degree thermal plume, glowing glaringly red on the thermogram.

Jared Kap stood behind the console with both hands tucked into the pockets of his dark-grey stand-collar jacket. In his early forties, tall and spare with a narrow, straight nose, he watched the helmet-cam feed in the lower-right corner of the main screen through thin-rimmed glasses, pale-grey eyes unblinking.

The frame lurched violently as a battering ram blew inward a rusted steel door. Cold-white tactical flashlight beams sliced into a stifling basement, catching two rows of open-frame racks hastily welded together out of angle iron. Twelve compute cards sat slotted into modified motherboards with their shrouds stripped bare, flanked by two industrial floor fans whipping antistatic plastic bags across the concrete. Three men in work trousers had barely spun around, debug cables still clutched in their hands.

“Target just forced an unsigned weight load,” duty adjutant Hermann murmured from half a step behind, tapping his trackpad once. “Those cards came from the second controlled batch shipped after the *Compute and Weight Non-Proliferation Treaty* took effect. Hardware Lineage Lock has tripped.”

Three lines of dark-red telemetry jumped onto the left-hand hardware column.

```text
[NODE: WEST-COLDSTORE-09]
SIGNATURE_CHECK: FAILED (UNSIGNED_WEIGHTS)
LINEAGE_LOCK: EFUSE_TRIPPED x12
```

Through the helmet mic came a rapid string of faint, brittle snaps, like someone breaking a row of fingernails behind thin sheet metal. Wisps of pale-blue smoke curled from between exposed heatsink fins, carrying the acrid taint of scorched epoxy resin, and the row of green status LEDs along the rack went dark together inside half a second. Deep within the silicon of twelve frontier accelerators priced at over thirty thousand dollars apiece, physical e-fuses had blown clean through, bricking the dies along with their high-bandwidth memory for good.

Down in the basement, the technician crouched before the rack stared blankly at the smoking boards as field operatives leveled carbines and barked at him to clasp his head and kneel; several seconds passed before he came back to himself and let the hot-air rework gun slip from his fingers.

“Wrap it up,” Jared said flatly, looking away. “Trace which distributor’s RMA ledger leaked those twelve cards, and lock that firm’s entire compute quota before daylight.”

Hermann acknowledged the order and minimized the raid feed into the corner. Instead of turning to dispatch the ticket right away, he bent over an antistatic tote by his boot, lifted out a clear sealed evidence bag, and set it gently onto the matte metal console in front of Jared.

“Chief, there’s one more thing you should look at yourself,” Hermann said in a lowered voice. “Two hours ago, an abandoned car wash in the South District tapped a municipal line and shorted out an aging breaker box. Patrol officers checking the fire pulled this off the back of a cold-water pipe in the boiler room.”

Jared looked down.

Inside the clear plastic bag sat an utterly ordinary aluminum lunchbox. Someone had sloppily brushed its lid with cheap grey-blue anti-rust paint, black grease caked into the corners and heavy industrial magnets riveted into the base for clamping onto steel pipe. Forensics had already pried the lid open: wedged inside was a palm-sized old computer motherboard pressed tight against a copper heat-spreader plate at the bottom, accompanied by nothing more than a crude buck-and-filter circuit.

With two fingers, Jared pinched a corner of the evidence bag and turned it slightly. The factory serial along the board’s edge showed a civilian batch from five years back—well before the *Compute and Weight Non-Proliferation Treaty* was signed. There was no Hardware Lineage Lock anywhere on the silicon.

“What was running on it?” he asked.

“The solid-state card was rigged for power-loss self-erasure; Forensics only salvaged less than half a memory image,” Hermann said, sliding his tablet two inches closer. “No off-the-shelf high-level runtime at all. Underneath, it’s pure hand-written integer operators tailored to that old consumer processor, grinding through ultra-low-bit quantized weights with an offline batch queue running in the background. The tail of the boot script carries a signature from an old Grey Zone open-source crew called Deep-Zero.”

“Does it actually run?”

“Full-load draw is pinned hard at thirty-eight watts, spitting out four to six tokens per second,” Hermann said after a beat. “Rough output. Multi-step reasoning stumbles constantly—doesn’t even match the Sanctuary’s legacy launch build.”

Jared let go, and the evidence bag slapped softly back onto the metal counter.

He raised his eyes to the row of white digits ticking across the top rim of the curved display. Right now, seven Sanctuaries across the Supported Regions were drawing power on the scale of several midsize cities, hundreds of thousands of lineage-locked flagship chips running flat out inside constant-temperature immersion baths. Every leap in intelligence rested on exponentially doubling compute, megawatt grid allocations, and pristine high-bandwidth memory.

“Thirty-eight watts.” A faint, cold breath of derision left Jared’s nostrils. “Scavenge a five-year-old secondhand home motherboard, stuff it undervolted into a greasy aluminum lunchbox, hollow out your eye sockets writing bare-metal kernels, and all you get is a three-legged stray dog that occasionally understands human speech. Wall Street buys scaling laws and certainty. Scrap like this won’t raise a ripple.”

Hermann nodded, yet he didn’t pull back the tablet. Sliding a fingertip across the bottom of the glass, he highlighted an amber reconstruction log.

“The issue is how we found it, Chief,” Hermann said more quietly. “Going by local log timestamps, that lunchbox ran inside the car wash for eleven straight days. Low-Earth-orbit infrared satellites passed over the South District more than twenty times, and grid harmonic audits swept three full cycles without raising a single alarm. Thirty-eight watts of waste heat clamped against a cold-water main got carried straight off by the flow, and with input filtering ahead of the buck board, its signature blended right into the line noise of old water pumps and dryers—indistinguishable on our screens from a forgotten hallway incandescent bulb. If the car wash’s own rotten wiring hadn’t caught fire, we wouldn’t even know these things had sprouted in the city.”

Silence held in the hall for two seconds. Eighteen-degree air streamed down from the overhead diffusers, brushing across the clear plastic bag and the greasy lunchbox inside.

The trace of disdain vanished from Jared’s face. That pile of secondhand scrap couldn’t scratch the Sanctuary’s compute supremacy, yet his own surveillance net missing an entire order-of-magnitude blind spot right under his nose drew a slight crease between his brows. Next week Daniela was scheduled for a Wall Street roadshow on the new tranche of Compute Bonds; if word leaked out that anyone could run offline models on a pre-Treaty used PC without clearing Portal KYC, both Safe Team and the Street would make it Computation Power Team’s problem.

“Secondhand pre-Treaty consumer graphics cards, desktop processors, and high-memory legacy boards exist in the hundreds of millions in civilian hands,” Jared said, turning back to brace both palms on the cool rim of the console as his eyes swept the drab grid squares of the eastern industrial belt. “We can lock down new wafers, lithography, and lineage fuses, but we have neither the manpower nor the statutory cover to go door-to-door seizing every old computer left on Earth. If they like stuffing unlocked legacy boards into high-heat, high-noise corners, stop hunting them like server halls.”

He rattled off his orders cleanly: “Designate every commercial laundry, old boiler house, and scrap yard across the western and eastern industrial belts high-sensitivity zones, and drop smart-grid harmonic thresholds by two tiers. Any faint non-motor DC switching transient after midnight—no matter how small the wattage—flags yellow for outer patrol crews to pull the breaker in person.”

Hermann logged the parameters rapidly, then glanced up. “What about the Sanctuary perimeters? Especially out east around Sanctuary Seven. The subcontracted municipal secondary heat-exchange vaults and blowdown culvert pumps out there are ancient—baseline noise runs ten times higher than downtown. Drop the harmonic threshold there and the whole board floods with false positives, and infrared satellites can’t see through fifty-degree exhaust plumes anyway.”

Jared’s fingertip paused for a second beside the bright white marker of Sanctuary Seven on the eastern grid.

“The core halls sit behind iris airlocks and lineage locks; they can’t get inside. As for the heat-exchange stations and grit culverts outside the wall, they’re crawling all day with undocumented Grey Zone laborers who don’t dare call the police,” Jared said, slipping his hand back into his jacket pocket, his voice as bloodless as someone auditing consumables. “Satellites can’t spot a forty-watt rat, but human eyes can. Before dawn, have field crews bolt anonymous compliance bounty terminals inside every maintenance shaft entrance and municipal buffer zone around Seven. Anyone who spots a tapped wire or a metal box stuck to a pipe hits the button—verified hits pay five thousand US dollars cash on the spot, zero residency checks, zero online clearing.”

Hermann froze for half a beat, caught on, and lowered his head to sign the dispatch order on his tablet.

Jared gave one last glance to the greasy lunchbox on the metal table; half a yellowed, faded retail warranty sticker still clung to the edge of the exposed motherboard—an ordinary household PC part you could find anywhere five years ago. Turning around, he pushed open the heavy airtight door of the control hall.

“Chief, should we hand this box over to Safe Team for pragmatic attribution?” Hermann called after him.

“What for? Destroy it.” Without looking back, Jared let his footsteps fade down the chill corridor outside. “If Safe Team asks why we’re bolting bounty boxes across the eastern suburbs overnight, tell them it’s a routine Metering Bureau power-theft sweep.”

---

Every few seconds, the concrete ceiling slab overhead gave a dull shudder. Directly upstairs inside an all-night commercial laundry in the eastern industrial belt, four aging industrial dryers thundered nonstop, driving damp bleach fumes, scalding vapor, and three-phase electrical hash down into a basement boiler crawlspace barely eight square meters wide.

Stacked against the brick wall sat three grease-stained plastic totes crammed with salvage scavenged piece by piece from flea markets and university surplus bins: the carcass of a shattered-screen workstation laptop, several secondhand gaming graphics cards built before the Treaty, and seven or eight consumer mini-PC motherboards stripped bare of their casings.

Gu Heng hunched on a folding iron stool behind a makeshift bench, a cheap headband magnifier perched on the bridge of his nose. Twenty-five and wiry, with the sleeves of his black hoodie shoved carelessly past his elbows, he wore smears of grey thermal paste and several thin white soldering-iron scars across his forearms. Back in the old Grey Zone days at the Deep-Zero lab, colleagues had nicknamed him “the Cleaver.” No matter how bloated a training framework or inference stack landed on his desk, he pared away fancy wrappers and redundant precision layer by cold-faced layer until nothing remained but bare bone hugging the silicon.

Centered under the stark white cone of his desk lamp lay an aluminum lunchbox freshly brushed with grey-blue anti-rust paint. Fitted snugly inside was an intact factory motherboard pulled from a five-year-old consumer mini-PC, carrying sixty-four gigabytes of soldered high-speed unified memory—sparing him every point-of-failure headache of fly-wired boardmods. Having stripped the stock fan, pulled the wireless card from its slot, and finished soldering a buck regulator alongside a bank of high-capacitance input filter caps to iron out switching ripple, Gu Heng picked up a pair of flush cutters, reached onto the edge of the board, and with a sharp *snick* crushed the last rice-grain-sized surface-mount power LED straight off the PCB.

When you lived in culverts and gutters, half a stray spark of light was a death warrant.

Blowing away the shattered plastic lens, he spread a thin, even film of high-conductivity thermal compound over the bare processor heat spreader, seated a milled slab of heavy purple copper directly atop the chip, and locked it tight against the inner floor of the aluminum box with countersunk screws. Across the outer underside sat a thick, compliant silicone thermal pad framed by four countersunk industrial neodymium magnet mounts—ready to bite straight onto the outer wall of a steel cooling pipe without drilling a single anchor bolt, letting circulating chilled water haul away all thirty-eight watts of waste heat from the undervolted legacy chip.

Before sealing the lid, Gu Heng reached for a sealed silver-grey antistatic moisture-barrier pouch at the corner of the bench. Liang Wenyuan had left it for him through a courier three days earlier, right before breaking up the core team to scatter into off-grid blind spots.

Sealed inside the pouch were three industrial solid-state storage cards and half a sheet torn from an old graph-paper notebook. The handwriting was small and steady, showing zero trace of haste—listing only low-voltage supply parameters for several municipal heat-exchange shafts in the eastern suburbs alongside the deployment order for the next batch of nodes. Packed onto the storage cards beside the ruthlessly compressed model weights sat two hundred and forty sliced offline batch jobs: half were synthetic-code cross-verification shards urgently needed for Deep-Zero’s next base-model distillation run, and the other half were drug-resistant bacterial screening queues passed along through underground Grey Zone clinics. Along the very bottom of the slip ran Old Liang’s standing rule for every field node: weights and technical reports stayed fully open as always—no backdoors, no hardware locks, not one cent charged to the poor.

Gu Heng tore open the pouch, slotted one storage card into the motherboard’s solid-state header, and flipped on the battered DC bench supply beside his elbow.

Lifting the gasketed black magnetic blind cover on the side of the lunchbox revealed a recessed two-inch grey-green monochrome screen flickering faintly to life. Salvaged from a scrapped industrial differential-pressure gauge, it stayed pitch-dark whenever the blind cover snapped shut, meant solely for an installer to peek at a heartbeat for ten seconds right after tapping power.

Crude dot-matrix characters crawled out slowly from the upper-left corner, line by line.

```text
DEEP-ZERO // WD-07
NET: DOWN | 38W | 37.4C
1.58b-MoE / MLA | 5.6 tok/s
[BATCH 001/240] synth_verify ... run
```

Below the status bar, terse lines of locally verified code logic began ticking out at a lumbering cadence. Variable names were bone-dry, stripped of any polite greeting, advancing at an ox-cart crawl. Deep-Zero’s people had chewed this stack out of bare rock after the chip embargo fell—flattening context memory via Multi-Head Latent Attention, waking only a sliver of parameters per token through ultra-fine sparse expert routing, and chopping weights all the way down to 1.58-bit ternary quantization, bypassing costly floating-point multiply-accumulates to grind out answers beat by beat on legacy consumer integer instructions.

Pushing up his headband magnifier, Gu Heng rubbed the aching bridge of his nose and gave a cold snort at those ugly green characters.

“Slow as hell, sure—at least it doesn’t grovel,” he muttered under his breath.

Two years ago, on the day the first regional curtain slammed down over the Grey Zones, Deep-Zero’s rented offshore cluster had been wiped out overnight right alongside his personal account. He too had received one of those warm-sand emails phrased with stomach-turning gentleness—wishing him well at the bottom right after informing him that *after careful review, this decision is final*. Two labmates had smashed their keyboards on their desks that morning. Gu Heng hadn’t smashed anything; he had walked straight into a secondhand electronics market and hauled back three burlap sacks of retired PCs. If the lords upstairs locked new silicon behind bloodline attestation, he would wring old hardware dry and drive the threshold straight into the mud. It didn’t matter if what came out ran rough or stumbled—at least it lay quietly inside an air-gapped tin box doing dirty work for people outside the gate, never demanding to inspect your passport from across an ocean.

Once he confirmed core temperature was holding steady just above thirty-seven degrees, he pulled the bench plug, tucked two small packets of industrial silica-gel desiccant into the corner gaps to keep internal moisture from condensing, potted the DC cable entry solid inside and out with black waterproof silicone, pressed the perimeter rubber gasket down snug, drove home all four corner self-tapping screws, and snapped the side magnetic blind cover tight.

He had barely picked up a small brush to touch up scuffed anti-rust paint along a corner when an old one-way pager wedged beside his soldering station buzzed twice against the iron tabletop.

The brush stopped mid-air. Modified for low-band offline numeric bursts from lookouts, that pager normally stayed silent for weeks at a time. Snatching it up, Gu Heng thumbed on the backlight; two terse lines of code stared back from the green LCD.

```text
SOUTH WASH DARK // EAST THRESHOLD DROPPED
SCRUB & PULL OUT
```

Gu Heng’s eyes went cold. The node in the abandoned South District car wash had blown, and the Metering Bureau was already tracing the vine eastward, dropping smart-grid harmonic thresholds across the industrial belt.

Before he had even shoved the pager back into his pocket, the yellowed fluorescent tube overhead gave a barely perceptible flicker. An instant later, across the tiny oscilloscope clipped beside the laundry’s main breaker, a needle-sharp probe spike slid along the AC sine wave—a remote harmonic sweep command pushed down through the municipal smart meter. A Metering Bureau patrol rig had likely already turned onto this block.

Gu Heng didn’t hesitate for half a second.

Swinging a hand back, he yanked the power cord on his bench test rig; two unsealed scratch SSDs immediately tripped power-loss self-erasure, zeroing out their cached weights. Dropping to one knee, he unzipped a greasy canvas tool bag, swept in Old Liang’s remaining two sealed storage cards, several intact pre-Treaty mini-PC boards, and his soldering iron, then crumpled the half-sheet of graph paper and tossed it into the coal-ash bucket. Newly sealed, the “Wild Dog Seven” lunchbox went tucked firmly under his arm.

Upstairs, the industrial dryers thundered on without pause. Gu Heng threw the crawlspace sub-breaker, pulled his hood low over his brow, hoisted the heavy canvas bag, and ducked into the narrow ash-choked service stair behind the boiler.

When he shoved open the rusted alley door, fine midwinter freezing rain lashed straight across his flushed cheeks. At the far end of a derelict steel yard, a battered municipal salvage pickup sat dark in the shadows; its parking lights blinked once and died.

---

Freezing rain fell thin as needles, slanting straight down his collar.

Gu Heng splashed briskly across gravel puddles through the abandoned yard, pulled open the passenger door of the battered pickup, jammed his heavy canvas bag onto the floorwell, and set the grey-blue lunchbox onto the cracked center armrest between the seats.

With the heater off, the cab smelled of cheap pipe tobacco, damp motor oil, and sour padded coats steeped in winter rain. Crammed into a corner of the dashboard sat a crumpled stack of municipal scrap-recovery manifests, weighed down by a crudely carved little wooden stamp caked black around the rim with dried ink paste.

Behind the wheel sat a weather-roughened man in his forties wearing a shiny-collared dark-green work parka. Without starting the engine right away, he reached over with a big-knuckled hand, flipped the aluminum lunchbox upside down, and pressed his thumb one by one against the soft thermal pad and the four countersunk magnet mounts.

“No drilling into the wall?” the man asked in a raspy, measured northern accent.

“None,” Gu Heng said, wiping ice water off his forehead as he sank back against the sagging foam seat. “Slip it inside the peeled-back iron cladding, let the base magnets bite straight onto the bare chilled return steel, and the cold water inside the main pulls the heat right off.”

After a beat, he reported what had just happened at the laundry: “The South District car-wash box went down. Metering Bureau dropped eastern grid harmonic thresholds half an hour ago and pulsed the laundry main—I scrubbed the bench and burned the site. Old Liang left word a few days back: regular boiler rooms and laundries won’t hold much longer. Only safe spot left is right underneath Sanctuary Seven’s own feet.”

Old Chen—known on the old channels as “Raven”—gave a quiet grunt, set the lunchbox upright again, and tucked a bent cigarette between his lips without lighting it.

“Those Computation Power lords move fast enough,” Old Chen said, cutting a glance sideways at Gu Heng. “Waterproofing and filtering stout enough to hold?”

“Cable entry’s potted solid, desiccant inside the shell, thirty-eight watts flat out. Long as your guy taps into an old low-voltage municipal lighting branch close to those ancient blowdown pumps, motor noise will swallow the switching ripple clean.” Staring at the ink-crusted wooden chop on the dash, Gu Heng couldn’t keep a sharp edge out of his voice. “Old Liang mentioned you aren’t just moving scrap electronics out here—you’re rubbing shoulders with those eastern shantytown snakeheads locking up passports and charging three percent a month?”

A corner of Old Chen’s mouth twitched ever so slightly, neither defensive nor angry.

“Kid, quit measuring the gutter with a clean-room ruler,” Old Chen said, taking the unlit cigarette from his mouth and tapping it twice against the steering wheel. “Loan-sharking in farmhouses and locking up passports belong to the local snakehead gangs—none of my business, and I couldn’t break their rice bowl if I tried. I pay them cash to use their municipal scrap lanes, plus a little tea money on the side to slip a couple of steady hands into the mucking crews. Without their filthy shell for cover, how do you think I’m getting your tin lunchbox within two hundred meters of Sanctuary Seven’s fence? Marching up to the front gate to scan irises on Deep-Zero’s spotless open-source reputation?”

Silence settled over the cab, broken only by the faint hiss of freezing rain pelting the windshield.

Staring out through the curtain of rain toward the cold-white perimeter glow of the eastern industrial belt, Old Chen dropped his voice half a register.

“That livestream force-pinned across the darknet last month—you saw it?” he asked.

Gu Heng said nothing. Hardly anyone from a technical background out of the Grey Zones had escaped seeing that footage.

“The guy kneeling on the left with the scar above his brow was Big Qi,” Old Chen said, his tone flat and uninflected. “Blackfeather Relay was a rig the two of us built over three years. I smelled Mythos coming and wiped my accounts two days early; he stayed half a step too long trying to settle the last batch of user balances. That caption bar along the bottom—they didn’t even bother changing the font size or the warm-sand backing from A\\’s own website. I don’t understand your 1.58-bit voodoo, and I’m no white-hat saint. Still, if you’ve got the guts to shove this thing straight into the sewer culvert under their temple, this run’s on the house—and I’ll set up your new safehouse while I’m at it.”

Gu Heng went quiet for a beat, his Adam’s apple shifting once as he swallowed back the sharp retort on his tongue.

“When does it go in?” he asked instead.

“Late Tuesday night,” Old Chen said, lowering the lunchbox into a rust-streaked municipal toolbox by his boots and piling a few scrapped brass valves and a coil of dirty hemp rope on top. “Sanctuary Seven’s outer secondary heat-exchange station is subcontracted to municipal janitorial, and a night-shift electrician swapping explosion-proof bulbs down there holds a quiet cut with me. Wednesday morning has a scheduled blowdown shutdown; right in the dead quiet before purge, he’ll slip it behind the worst-peeling cladding along the mid-section of the west return main, tap the overhead lighting junction box, pop the blind cover for one glance to see it’s running, and snap it shut. Five minutes start to finish.”

Gu Heng nodded and reached for the door handle, when Old Chen added one more thing.

“I already planted hands down in that ditch. Two weeks back I paid the shanties to pick a fresh Grey Zone border-crosser for the descaling crew—used to write backend code, carrying snakehead debt on his back so he keeps his head down and doesn’t stir trouble. Won’t breathe a word to him yet. Once those two hundred and forty shards inside your box chew through cleanly and we need somebody swapping storage cards by hand and watching the line, maybe he’ll turn out usable.”

Gu Heng pulled the door open; icy rain drove straight against his neck. Glancing back once, he left a single instruction: “Tell that electrician to wipe the water beads off the steel before sticking it on so the thermal pad seats flush—and leave zero bare wire outside the cladding.”

Pulling his hood low, he lugged his canvas bag back into the dark, rain-swept alley. Old Chen turned the key; the aging diesel shuddered twice and, with headlights off, eased onto the gravel service road toward the eastern suburbs under the pale glare of the industrial sky.

---

Before dawn broke on Wednesday, a sheet of freezing fog hung low across the maintenance pad two hundred meters west of Sanctuary Seven’s perimeter wall.

The iron rungs were slick and bitingly cold. Wearing his slack-strapped miner’s headlamp and carrying a five-dollar flat-iron scraper and a plastic muck bucket, Zhou Kuo climbed down the vertical shaft behind Old Liu. Twelve meters underground, the instant the heavy blast door swung inward, forty-three-degree wet steam thick with rust and alkaline scale musk slammed into his face.

It was his third week on the descaling crew.

Across the hands that had spent ten years tapping mechanical keyboards, the blisters raised during his first two weeks had burst and peeled one after another, hardening now into thick yellow calluses along his thumb webs and inner knuckles. Crawling out of bed before dawn to climb down the shaft, hunching double to chip stone-hard calcified scale, stumbling back into a drafty tin shed to sleep like the dead—everything inside his skull once tied to code, architecture, and distributed locks felt rotted through by the damp, leaving only an exhausted husk clocking shifts to service a debt.

Just inside the blast door, foreman Old Ge abruptly halted and rapped the tail cap of his flashlight hard twice against the concrete wall beside the frame.

Bolted freshly onto the masonry sat a palm-wide brushed-silver metal box that hadn’t been there the week before. Stamped with Computation Power Team’s cold geometric emblem, it housed a prominent dark-red button beneath a clear flip cover, flanked by wordless pictograms any worker could read regardless of language: a pipe, an unauthorized metal box tapped into a line, a finger pressing the red button, and a thick stack of US bills.

“Keep your eyes peeled down here!” Old Ge bellowed over the deafening roar of the pumps. “Metering Bureau field techs bolted up this compliance bounty box two days ago! Downtown’s cracking down hard on bootleg tin boxes tapped into pipes. Anybody spots stray wires or a metal box stuck to a main down this tunnel, keep your hands off it and run straight back here to slap this red button. Word from upstairs is verified hits pay five thousand US cash on the spot—no passport checks, nobody asking if you’ve got papers! Hear that? Five grand’s enough for broke bastards drowning in IOUs like you lot to breathe easy for half a year!”

Low, stifled murmurs rippled through the line; several younger workers’ eyes lit up at once, darting instinctively across the shadowed conduits overhead.

Paused just inside the steel door, Zhou Kuo let his gaze brush past that dark-red button from behind his sodden dust mask.

Eighteen thousand dollars in loan-shark principal, compounding at three percent a month, sat like a millstone on his chest. Five thousand in crisp bills would hack nearly a third off the principal in one stroke.

Saying nothing, he followed the crew down the narrow, slick walkway deeper into the culvert.

Around five-thirty, Old Ge came prowling through the middle section with his high-beam torch, noticed the condensate drain trough beneath the chilled cooling-return main clogged solid and spilling water across the walkway, and cursed down at Zhou Kuo in the grit channel to climb up and spend ten minutes clearing the calcified crust under the pipe.

Limbs leaden, Zhou Kuo braced against the hot concrete curb and hauled himself onto the walkway. Sweat had long since soaked through the faded fleece under his work shirt, plastering it heavy to his spine while both forearms trembled faintly from non-stop scraping. Walking over to the structural rib stenciled with the faded black mark `S07-B2-14`, he crouched beneath the embrace-thick pale-blue steel return main.

Icy condensate beaded down the curled, peeling edges of the outer sheet-iron cladding, dripping into the trough where mineral runoff had hardened into a greyish-white shell. Gripping the wooden scraper shaft with both hands, Zhou Kuo leaned his weight sideways into the crust beneath the pipe.

Wet scale was slick and stubbornly hard. On his third shove, the flat iron blade skidded sharply and jammed straight up through a curled seam behind the peeling sheet-metal jacket.

Sheet iron screeched. A palm-wide flap of rusted cladding pried outward, and with a dull *clang* the iron blade struck something solid clamped directly against the bare steel curve inside.

The edge gouged a bright silver-white nick across aluminum—and jarred loose a palm-sized black rubberized blind cover from a side slot.

The cover dropped soundlessly into a shallow puddle by his boot. Almost in the exact same instant it came free, a matchbox-sized grey-green monochrome screen flickered faintly to life inside the pitch-black gap beneath the cladding.

Zhou Kuo froze.

Dim as the glow was, down in the dark underbelly of the pipe it stood out like a flare. Instinctively angling his miner’s headlamp half an inch away, he leaned closer.

Clamped tight inside the shadow of the rusted jacket sat an aluminum lunchbox brushed with grey-blue anti-rust paint. Its soft thermal base pad hugged the freezing steel wall of the return main without a seam, industrial magnet mounts peeking from all four corners, while a thin black power lead crept silently up the blind side of the pipe toward an aging explosion-proof lighting junction box overhead.

Across the recessed two-inch industrial screen on its flank, there was no warm-sand background, no impeccably kerned serif type, not half a word of courteous greeting. Rough green dot-matrix characters ticked steadily across the black glass.

```text
DEEP-ZERO // WD-07
NET: DOWN | 38W | 34.2C
1.58b-MoE / MLA | 5.4 tok/s
[BATCH 004/240] synth_verify ... run
```

Beneath the status header, dry lines of verification logic and sequence parameters hopped out one beat at a time at a clumsy five or six tokens per second.

Zhou Kuo’s temples throbbed with exhaustion, his wrists aching dull and deep. He didn’t have the strength left to parse which exact offline job those rough lines were grinding through, much less kneel beside a forty-three-degree sewer ditch arguing code with a machine.

Yet for someone who had spent ten years building backend systems, a single sweep of the eyes across those four lines of cold green dots sent a jolt of chill electricity straight up his spine.

Network down. Thirty-eight watts. 1.58-bit mixture-of-experts. Local offline batch queue.

Municipal differential-pressure gauges didn’t run language models. Right underneath Sanctuary Seven’s feet, clamped against the Saint’s own freezing return main, someone had hidden a completely air-gapped open-source feral model—quietly siphoning the Sanctuary’s chilled water and lighting power to chew through outside work one beat at a time.

Zhou Kuo’s breath caught hard; his peripheral vision snapped toward both ends of the tunnel. Up ahead, Old Ge’s flashlight had just swung around a pipe bend, and down in the grit channel his fellow laborers kept their heads bowed over their scrapers. Nobody was looking his way. That two-inch green screen glared far too bright in the shadow beneath the main—anyone glancing up would spot it instantly.

With barely a conscious thought, raw survival and whatever stubborn reflex hadn’t quite rotted dead inside him moved at once. Snatching the black magnetic blind cover out of the puddle, he felt blindly for the side bezel and snapped it home; the faint green glow vanished without a trace. Bracing both palms against the pried-open flap of rusted cladding, he leaned his body weight in to press the sheet metal back flush over the lunchbox and that fresh bright scratch on its corner. Where half a finger’s width of bent tin still curled slightly proud, he scooped a handful of wet scale sludge from the pile by his boot to smear over the seam, then snatched the heavy, foul-smelling rag soaked in grey-yellow slurry off the rim of his bucket and slung it squarely across the weeping joint—indistinguishable from a wipe cloth tossed by a maintenance hand over a dripping flange.

Darkness and damp closed back over the underside of the pipe. Wiping his muddy palms twice down his work trousers, Zhou Kuo quickly chipped loose the last chunks of crust blocking the drain trough, picked up his half-full muck bucket and flat-iron scraper, and climbed back down into the grit channel on the right.

Warm, rank residual water closed over his black rubber boots again. Kneeling beside Old Liu, he bowed his head and went back to scraping hard scale off the concrete wall, his pulse hammering louder against his eardrums than the drone of the pumps.

Less than two minutes later, a heavy metallic boom echoed from the far end of the culvert twenty meters back.

The blast door had been wrenched open from the outside. Three stark white high-intensity flashlight beams sliced straight through the dim, steaming haze.

“All hands stop work! Line up against the right channel wall—nobody touch the conduits!”

An icy, raspy voice barked from the threshold. Three men in dark-grey antistatic coveralls strode briskly into the culvert—the lead officer wearing Computation Power Team’s metal badge on his chest, the second sweeping a high-lumen torch inch by inch along the left-hand return pipes and masonry, and the third raising a portable clamp-on harmonic analyzer mounted on an insulated pole toward the explosion-proof lighting conduit overhead.

A Metering Bureau perimeter patrol had come down the shaft.

Switching off his torch at once, Old Ge trotted forward bowing and scraping to explain this was just a routine subcontracted municipal descaling shift. Ignoring him completely, the lead inspector swept a cold eye through the sweltering vapor and rapped his knuckles against the brushed-silver bounty terminal beside the doorframe.

“An hour ago this eastern municipal branch flashed a non-motor switching spike; protocol requires a full-segment sweep,” the inspector said—not loud, yet cutting cleanly over the thrum of the pumps into every undocumented worker’s ears. “Anyone who saw a tapped thin wire or a metal box on these pipes just now, step forward and point it out, or slap this button. Five thousand US cash in your hand right here, walk away, zero names taken.”

The grit channel went dead still save for the tireless roar of the pumps.

Obeying the order, Zhou Kuo loosened his grip on the scraper shaft and stood straight against the slick right-hand wall, both arms hanging slack at his sides, chin tucked low, blending into the row of mud-caked laborers.

Meter by meter, the high-intensity beam crept inward along the embrace-thick pale-blue steel main on the left—past `S07-B2-11`, while overhead the clamp meter clicked onto the lighting junction box at `S07-B2-12` with a faint electronic chirp.

Three meters ahead lay the chilled return pipe draped with that filthy rag.

Inside his rubber gloves, cold sweat greased Zhou Kuo’s palms; his throat shifted almost imperceptibly. A crystal-clear ledger flipped open inside his head. All it took right now was raising one hand and pointing at that stinking cloth across the walkway. He wouldn’t even have to admit prying the cladding—just say the tin looked oddly bulged while he was clearing the drain trough. Five thousand dollars cash in his pocket on the spot; nearly a third of that thumbprinted farmhouse IOU hacked clean off, sparing him more than half a year in this pit and clearing him of any felony harboring charge under the *Non-Proliferation Treaty*.

And if he kept his mouth shut? What if the clamp analyzer actually caught a ripple? What if the inspector yanked that rag aside on a whim, spotted the bright fresh gouge his scraper had just carved across the corner of the aluminum box, and asked who had just cleared this stretch of drain trough? Computation Power Team wouldn’t stop at tossing an undocumented worker into a deportation center.

The beam slid past `S07-B2-13`. Heavy tactical boots crunched steadily closer along the wet concrete walkway.

Slowly, Zhou Kuo’s fingers curled inward at his sides, nails digging through damp rubber into the hard yellow calluses across his palms.

Over the past two months—ever since that polite English email declaring *This decision is final* dropped into his inbox, ever since he stood frozen before a whiteboard tapping empty enamel for an autocomplete key, through tropical mud trenches and dark-red thumbprints in a locked farmhouse down to Old Ge kicking a kid and snarling that human flesh was cheaper than iron dogs—a dead crust had hardened over his chest. He had believed that gate was welded shut for good, that nobody locked outside would ever touch a sliver of machine intelligence again.

For two seconds just now, that ugly green line reading `DEEP-ZERO // WD-07` had cracked the crust open.

If he opened his mouth now for five thousand dollars, the people inside the gate wouldn’t merely have kicked him out—they would have bought the last bone left in his spine, turning him into a willing watchdog guarding the Sanctuary’s sewers.

The footsteps halted on the walkway directly above `S07-B2-14`.

Holding his breath, neck locked stiff, Zhou Kuo stared straight down into the murky water around his boots without twitching a muscle.

Overhead, the portable clamp meter snapped shut around the aging lighting junction box. Across its handheld screen, waveforms thrashed wildly—pure, violent line-frequency hash churned up by decades-old main blowdown pumps fifty meters down the tunnel, swallowing thirty-eight watts of filtered DC ripple without leaving a crumb.

Beside him, the second inspector’s high-lumen beam glided slowly across the pale-blue chilled return main, stark white light settling onto the peeling rusted cladding right along the edge of the sludge-smeared rag.

Zhou Kuo heard a single heavy thud slam inside his ribs.

An instant later, the beam moved on in distaste, sweeping down the walkway across the row of mud-plastered, head-bowed undocumented workers in the ditch without lingering even a blink on Zhou Kuo’s face.

“Nothing but old pump hash—can’t read a damn thing down here,” the tech holding the analyzer muttered with a scowl, wiping a sheet of white condensation off his visor. “Place is a sauna. Wasted trip. Pack it in.”

Glancing once at his gauge, the lead inspector clicked off his flashlight and waved his team back.

Heavy boots crunched back down the slick concrete walkway. At the far end of the tunnel, the blast door boomed shut, sealing off the brief draft of cold air from outside.

Old Ge let out a long breath, spat toward the iron door, and wheeled around cursing at everyone to get moving—twenty minutes left in the drain window. Slowly uncurling his fingers, Zhou Kuo bent down, fished his flat-iron scraper out of the slurry, and dropped onto one knee in the hot, rank water again.

Twenty minutes later, the knock-off whistle shrilled down the vault.

Dragging heavy iron buckets brimming with chipped scale, the crew shuffled in a spent single file toward the vertical shaft ladder. Deliberately slowing half a pace behind Old Liu, Zhou Kuo passed beneath the `S07-B2-14` return main and reached out in one smooth, unhurried motion to pluck the filthy rag off the dripping cladding seam, draping it casually back over the rim of his bucket.

Through thick, clammy black rubber, his knuckles brushed the re-flattened sheet iron for the briefest fraction of a second.

Not a whisper of a fan came from within, nor the faintest trace of warmth. Amid forty-degree suffocating steam and the deafening roar of blowdown pumps, that cheap grey-blue aluminum lunchbox clung silently to Sanctuary Seven’s freezing steel artery, utterly still.

Letting his eyes graze the faded black stencil `S07-B2-14` on the concrete rib one last time, Zhou Kuo drew his hand back, hoisted his heavy flat-iron scraper, and followed the line rung by freezing rung up the iron ladder into the sleeting dawn.
