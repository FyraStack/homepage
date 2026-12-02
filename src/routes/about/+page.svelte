<script lang="ts">
  import type { Snippet } from "svelte";
  import acmUmnMark from "#lib/assets/about/acm-umn.webp";
  import addisonPhoto from "#lib/assets/about/addison.jpg";
  import billPhoto from "#lib/assets/about/bill.jpg";
  import calebPhoto from "#lib/assets/about/caleb.jpg";
  import cappyPhoto from "#lib/assets/about/cappy.jpg";
  import deepComputingWordmark from "#lib/assets/about/deepcomputing.webp";
  import fossWikiMark from "#lib/assets/about/fosswiki.webp";
  import gentooMark from "#lib/assets/about/gentoo.svg";
  import introSkipperMark from "#lib/assets/about/intro-skipper.webp";
  import jonahPhoto from "#lib/assets/about/jonah.jpg";
  import junePhoto from "#lib/assets/about/june.jpg";
  import kazumiMark from "#lib/assets/about/kazumi.webp";
  import lleytonPhoto from "#lib/assets/about/lleyton.jpg";
  import ogcMark from "#lib/assets/about/ogc.svg";
  import owenPhoto from "#lib/assets/about/owen.jpg";
  import paperlessMark from "#lib/assets/about/paperless.svg";
  import valeMark from "#lib/assets/about/vale.svg";
  import waybackMark from "#lib/assets/about/wayback.webp";
  import willowPhoto from "#lib/assets/about/willow.jpg";
  import aboutHeroDither from "#lib/assets/about-hero-dither.webp";
  import ClosingCta from "#lib/components/landing/closing-cta.svelte";
  import ContactForm from "#lib/components/landing/contact-form.svelte";
  import DitherBackground from "#lib/components/landing/dither-background.svelte";
  import GithubMark from "#lib/components/landing/github-mark.svelte";
  import { openNote } from "#lib/components/landing/open-note.svelte";
  import TextLink from "#lib/components/landing/text-link.svelte";
  import { Label } from "#lib/components/ui/label/index.js";
  import * as Select from "#lib/components/ui/select/index.js";
  import { Textarea } from "#lib/components/ui/textarea/index.js";
  import { contactLimits, contactTopics } from "#lib/contact.js";
  import { sendContactMessage } from "#lib/contact.remote.js";
  import { socialLinks } from "#lib/site.js";
  import Bluesky from "~icons/nucleo/bluesky";
  import Discord from "~icons/nucleo/discord";
  import GithubIcon from "~icons/nucleo/github";
  import Globe from "~icons/nucleo/globe";
  import Mastodon from "~icons/nucleo/mastodon";
  import Twitter from "~icons/nucleo/twitter";

  const linkGroups = [
    {
      label: "Community",
      links: [
        { href: socialLinks.discord, icon: Discord, label: "Discord" },
        {
          href: socialLinks.github,
          icon: GithubIcon,
          label: "GitHub",
        },
      ],
    },
    {
      label: "Socials",
      links: [
        { href: socialLinks.x, icon: Twitter, label: "Twitter" },
        { href: socialLinks.bluesky, icon: Bluesky, label: "Bluesky" },
        { href: socialLinks.fediverse, icon: Mastodon, label: "Fediverse" },
      ],
    },
  ];

  const facts: { note: string | Snippet; value: string | Snippet }[] = [
    { note: "An open-source community", value: "Backed by Fyra Labs" },
    { note: openNote, value: "Truly open cloud" },
    { note: "Our network", value: networkValue },
  ];

  interface TeamMember {
    github?: string;
    name: string;
    photo: string;
    role: string;
    website?: string;
  }

  const team: TeamMember[] = [
    {
      github: "lleyton",
      name: "Lleyton “Lea” Gray",
      photo: lleytonPhoto,
      role: "Chief Executive Officer",
      website: "https://ultraviolet.sh/",
    },
    {
      github: "Owen-sz",
      name: "Owen Zimmerman",
      photo: owenPhoto,
      role: "Chief Business Officer",
      website: "https://owenzimmerman.com/",
    },
    {
      name: "Bill Schouten",
      photo: billPhoto,
      role: "Director, Business Relations",
    },
    {
      github: "addidotlol",
      name: "Addison LeClair",
      photo: addisonPhoto,
      role: "Developer Relations Lead",
      website: "https://addi.lol/",
    },
    {
      github: "june-fish",
      name: "June Fish",
      photo: junePhoto,
      role: "Director, Software Engineering",
      website: "https://june.fish/",
    },
    {
      github: "TheHeroBrine422",
      name: "Caleb Jones",
      photo: calebPhoto,
      role: "Software Engineer",
    },
    {
      github: "Its-J",
      name: "Jonah",
      photo: jonahPhoto,
      role: "Operations Advisor",
    },
    {
      github: "korewaChino",
      name: "Cappy Ishihara",
      photo: cappyPhoto,
      role: "Software Engineer",
      website: "https://cappuchino.xyz/",
    },
    {
      github: "halfcyan",
      name: "Cypress Reed",
      photo: willowPhoto,
      role: "Backend & Hardware Engineer",
      website: "https://willowidk.dev/",
    },
  ];

  const [defaultContactTopic] = contactTopics;
  let contactTopic = $state<string>(defaultContactTopic);
</script>

<svelte:head>
  <title>About · Fyra Stack</title>
  <meta content="About · Fyra Stack" property="og:title">
  <meta
    content="Fyra Stack is an open-source cloud in Chicago from the folks behind Fyra Labs. Meet the team that builds and runs it."
    name="description"
  >
  <meta
    content="Fyra Stack is an open-source cloud in Chicago from the folks behind Fyra Labs. Meet the team that builds and runs it."
    property="og:description"
  >
</svelte:head>

{#snippet textOrSnippet(
  content: string | Snippet
)}
  {#if typeof content === "string"}
    {content}
  {:else}
    {@render content()}
  {/if}
{/snippet}

{#snippet networkValue()}
  <TextLink href="https://fyra.network">AS402292</TextLink>
{/snippet}

{#snippet wideSponsor(
  href: string,
  logo: string,
  name: string
)}
  <li
    class="col-span-2 flex h-37 flex-col items-center justify-center gap-3.5 bg-background pb-1"
  >
    <a
      class="flex h-13 items-center gap-3.5 transition-opacity hover:opacity-80"
      {href}
      rel="noopener"
      target="_blank"
    >
      <img alt="" class="size-10 object-contain sm:size-13" src={logo}>
      <span class="text-lg font-semibold tracking-[-0.018em] sm:text-2xl"
        >{name}</span
      >
    </a>
    <span class="text-[13px] text-muted-foreground">Sponsored servers</span>
  </li>
{/snippet}

{#snippet sponsor(
  href: string,
  logo: string,
  name: string,
  logoClass = "size-10"
)}
  <li
    class="flex h-37 flex-col items-center justify-center gap-3 bg-background pb-1"
  >
    <a
      class="flex h-10 items-center gap-2.5 transition-opacity hover:opacity-80"
      {href}
      rel="noopener"
      target="_blank"
    >
      <img alt="" class="{logoClass} object-contain" src={logo}>
      <span class="text-base font-semibold tracking-[-0.011em]">{name}</span>
    </a>
    <span class="text-xs text-muted-foreground">Sponsored servers</span>
  </li>
{/snippet}

<main>
  <!-- Hero: headline over a dithered shader, with three quick facts -->
  <section class="relative isolate overflow-hidden border-b border-border">
    <DitherBackground
      class="-z-10"
      poster={aboutHeroDither}
      priority
      settings={{
        clearAmount: 1,
        clearH: 0.5,
        clearW: 1.11,
        clearX: -0.055,
        clearY: 0.42,
        driftX: -1.12,
        driftY: -1.14,
        fadeBottom: 0.45,
        fadeTop: 0,
        intensity: 0.7,
        scale: 2.2,
        seed: 22,
        shimmer: 0.25,
        shimmerRate: 0.4,
        speed: 0.09,
      }}
    />

    <div class="page-container flex flex-col gap-20 pt-24 lg:gap-30 lg:pt-32">
      <div class="flex max-w-205 flex-col gap-6">
        <h1
          class="text-5xl/[1.05] font-semibold tracking-[-0.03em] sm:text-7xl/[1.03] lg:text-[80px]/[82px]"
        >
          Infrastructure<br>for everyone
        </h1>
        <p class="max-w-140 text-lg/[29px] text-pretty text-muted-foreground">
          An open-source cloud from the team behind Fyra Labs.
        </p>
      </div>

      <dl class="-mt-8 grid border-t border-border sm:mt-0 sm:grid-cols-3">
        {#each facts as fact, index (fact.value)}
          <div
            class="flex flex-row-reverse items-baseline justify-between gap-6 py-4 sm:flex-col-reverse sm:justify-start sm:gap-2.5 sm:pt-7 sm:pb-10 {index >
            0
              ? "border-t border-border sm:border-t-0 sm:border-l sm:pl-7"
              : ""}"
          >
            <dt
              class="max-w-44 text-right text-sm text-pretty text-muted-foreground sm:max-w-none sm:text-left"
            >
              {@render textOrSnippet(fact.note)}
            </dt>
            <dd
              class="shrink-0 text-lg font-semibold tracking-[-0.017em] sm:text-2xl"
            >
              {@render textOrSnippet(fact.value)}
            </dd>
          </div>
        {/each}
      </dl>
    </div>
  </section>

  <!-- Why we exist: the story behind Stack -->
  <section class="border-b border-border pt-20 pb-20 lg:pt-32 lg:pb-28">
    <div class="page-container flex flex-col justify-between gap-8 lg:flex-row">
      <h2
        class="text-4xl/[1.15] font-semibold tracking-[-0.02em] lg:w-120 lg:text-[40px]/[46px]"
      >
        Why we exist
      </h2>
      <div
        class="flex flex-col gap-6 text-lg/[31px] text-pretty text-muted-foreground lg:w-160"
      >
        <p>
          We spent years scaling infrastructure to support open-source, reaching
          millions of unique clients every month, quickly discovering: hosting
          sucks.
        </p>
        <p>
          So, we built Stack. Open software, transparent pricing, and a team who
          cares as much as you. We charge you for what you use. We don't sell
          your data or lock you in.
        </p>
      </div>
    </div>
  </section>

  <!-- Team: everyone who builds and supports Stack -->
  <section class="border-b border-border py-20 lg:py-28">
    <div class="page-container flex flex-col gap-14">
      <div class="flex flex-col justify-between gap-4 md:flex-row md:items-end">
        <h2 class="text-4xl font-semibold tracking-[-0.02em] lg:text-[40px]">
          Meet the team
        </h2>
      </div>
      <ul
        class="grid gap-px border border-border bg-border sm:grid-cols-2 lg:grid-cols-3"
      >
        {#each team as member (member.name)}
          <li class="flex items-center gap-5 bg-background px-8 py-7">
            <img
              alt=""
              class="size-14 shrink-0 object-cover outline outline-offset-[-0.5px] outline-white/8"
              height="56"
              loading="lazy"
              src={member.photo}
              width="56"
            >
            <div class="flex min-w-0 flex-col gap-1.5">
              <div class="flex items-center gap-1.5">
                <span class="text-[17px] font-semibold tracking-[-0.012em]"
                  >{member.name}</span
                >
                {#if member.github || member.website}
                  <div class="-my-1 flex -translate-y-px items-center">
                    {#if member.github}
                      <a
                        aria-label="{member.name} on GitHub"
                        class="flex size-7 items-center justify-center text-muted-foreground transition-colors hover:bg-gray-850 hover:text-foreground"
                        href="https://github.com/{member.github}"
                        rel="noopener"
                        target="_blank"
                      >
                        <GithubMark class="size-4" />
                      </a>
                    {/if}
                    {#if member.website}
                      <a
                        aria-label="{member.name}'s website"
                        class="flex size-7 items-center justify-center text-muted-foreground transition-colors hover:bg-gray-850 hover:text-foreground"
                        href={member.website}
                        rel="noopener"
                        target="_blank"
                      >
                        <Globe class="size-4" />
                      </a>
                    {/if}
                  </div>
                {/if}
              </div>
              <span class="text-sm/[21px] text-muted-foreground"
                >{member.role}</span
              >
            </div>
          </li>
        {/each}
      </ul>
    </div>
  </section>

  <!-- Partners: partner company and sponsored communities -->
  <section class="border-b border-border py-20 lg:py-24">
    <div
      class="page-container flex flex-col gap-12 lg:flex-row lg:items-center lg:gap-20"
    >
      <div class="flex flex-col gap-3 lg:w-90 lg:shrink-0">
        <h2 class="text-[28px] font-semibold tracking-[-0.018em]">
          Part of the community
        </h2>
        <p class="text-base/[26px] text-pretty text-muted-foreground">
          Our partners, and the open-source communities we sponsor.
        </p>
      </div>
      <div class="@container min-w-0 flex-1">
        <ul
          class="grid grid-cols-2 gap-px border border-border bg-border @2xl:grid-cols-4"
        >
          <li
            class="col-span-2 flex h-56 flex-col items-center justify-center gap-5 bg-background px-6 pb-1 @2xl:row-span-2 @2xl:h-auto"
          >
            <a
              class="flex max-w-full transition-opacity hover:opacity-80"
              href="https://deepcomputing.io"
              rel="noopener"
              target="_blank"
            >
              <img
                alt="DeepComputing"
                class="h-9 w-72 max-w-full object-contain"
                src={deepComputingWordmark}
              >
            </a>
            <span class="text-sm text-muted-foreground">Partner</span>
          </li>
          {@render wideSponsor(
            "https://opengamingcollective.org",
            ogcMark,
            "Open Gaming Collective"
          )}
          {@render sponsor("https://acm.umn.edu", acmUmnMark, "ACM UMN")}
          {@render sponsor(
            "https://foss.wiki",
            fossWikiMark,
            "FOSS Wiki",
            "size-8"
          )}
          {@render wideSponsor(
            "https://gentoo.org",
            gentooMark,
            "Gentoo Linux"
          )}
          {@render wideSponsor(
            "https://demo.paperless-ngx.com",
            paperlessMark,
            "Paperless-ngx"
          )}
          {@render sponsor(
            "https://github.com/intro-skipper/intro-skipper",
            introSkipperMark,
            "Intro Skipper",
            "size-9"
          )}
          {@render sponsor("https://kazumi.app", kazumiMark, "Kazumi")}
          {@render sponsor("https://vale.sh", valeMark, "Vale", "size-8")}
          {@render sponsor(
            "https://docs.wabarc.eu.org",
            waybackMark,
            "Wayback"
          )}
        </ul>
      </div>
    </div>
  </section>

  <!-- Find us: office, company, and contact details -->
  <section class="border-b border-border py-20 lg:py-28">
    <div
      class="page-container flex flex-col justify-between gap-12 lg:flex-row"
    >
      <div class="flex flex-col gap-4 lg:w-110">
        <h2
          class="text-4xl/[1.15] font-semibold tracking-[-0.02em] lg:text-[40px]/[46px]"
        >
          Around the world
        </h2>
        <p class="text-base/[26px] text-pretty text-muted-foreground">
          Our hardware lives in Chicago, but the people who run it and our
          community are spread around the world.
        </p>
      </div>
      <dl class="flex flex-col border-b border-border lg:w-160">
        <div class="flex justify-between gap-6 border-t border-border py-5">
          <dt class="text-sm text-muted-foreground">Company</dt>
          <dd class="text-right text-base/6">Fyra Stack Limited</dd>
        </div>
        <div class="flex justify-between gap-6 border-t border-border py-5">
          <dt class="text-sm text-muted-foreground">Support</dt>
          <dd class="text-right text-base/6">
            <TextLink href="mailto:support@fyrastack.com"
              >support@fyrastack.com</TextLink
            >
          </dd>
        </div>
        {#each linkGroups as group (group.label)}
          <div class="flex justify-between gap-6 border-t border-border py-5">
            <dt class="text-sm text-muted-foreground">{group.label}</dt>
            <dd
              class="flex flex-wrap justify-end gap-x-5 gap-y-2 text-right text-base/6"
            >
              {#each group.links as link (link.href)}
                <a
                  class="inline-flex items-center gap-2 text-foreground underline decoration-gray-600 underline-offset-4 transition-colors hover:decoration-foreground"
                  href={link.href}
                  rel="noopener"
                  target="_blank"
                >
                  <link.icon aria-hidden="true" class="size-4 shrink-0" />
                  {link.label}
                </a>
              {/each}
            </dd>
          </div>
        {/each}
      </dl>
    </div>
  </section>

  <!-- Contact: remote form that forwards to our Discord -->
  <section class="border-b border-border py-20 lg:py-28" id="contact">
    <div
      class="page-container flex flex-col justify-between gap-12 lg:flex-row"
    >
      <div class="flex flex-col gap-4 lg:w-110">
        <h2
          class="text-4xl/[1.15] font-semibold tracking-[-0.02em] lg:text-[40px]/[46px]"
        >
          Get in touch
        </h2>
        <p class="text-base/[26px] text-pretty text-muted-foreground">
          Questions about sales, colocation, partnerships, or anything else?
          Contact us and someone on the team will reply by email.
        </p>
      </div>

      <ContactForm
        class="lg:w-160"
        form={sendContactMessage}
        idPrefix="contact"
        onSent={() => {
          contactTopic = defaultContactTopic;
        }}
        submitLabel="Send message"
      >
        <div class="flex flex-col gap-2 sm:col-span-2">
          <Label for="contact-topic">Topic</Label>
          <Select.Root
            name={sendContactMessage.fields.topic.as("select").name}
            type="single"
            bind:value={contactTopic}
          >
            <Select.Trigger class="h-9 w-full" id="contact-topic">
              {contactTopic}
            </Select.Trigger>
            <Select.Content class="">
              {#each contactTopics as topic (topic)}
                <Select.Item class="" label={topic} value={topic} />
              {/each}
            </Select.Content>
          </Select.Root>
        </div>
        <div class="flex flex-col gap-2 sm:col-span-2">
          <Label for="contact-message">Message</Label>
          <Textarea
            class=""
            id="contact-message"
            maxlength={contactLimits.message}
            required
            rows={5}
            {...sendContactMessage.fields.message.as("text")}
          />
        </div>
      </ContactForm>
    </div>
  </section>

  <ClosingCta />
</main>
