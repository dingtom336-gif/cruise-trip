# Playbooks — cruise-trip

> CLI command sequences. Knowledge is for parameter mapping — never answer without executing.

---

## Playbook A: Ocean Cruise

**Trigger:** "ocean cruise"

```bash
flyai keyword-search --query "邮轮 {dest}"
```

**Output emphasis:** Ocean cruise itineraries.

---

## Playbook B: River Cruise

**Trigger:** "Yangtze river cruise"

```bash
flyai keyword-search --query "长江游轮"
```

**Output emphasis:** River cruise options.

---

## Playbook C: Luxury Cruise

**Trigger:** "luxury cruise"

```bash
flyai keyword-search --query "豪华邮轮 {dest}"
```

**Output emphasis:** Premium cruise experiences.

---

