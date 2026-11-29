medina-thread
import type * as React from "react";
import { createFileRoute, Link, useNavigate } from "@tanstack/react-router";
import { ArrowRight, BadgeCheck, Banknote, Instagram, RefreshCw, Star, Truck } from "lucide-react";
import { toast } from "sonner";
import { Button } from "@/components/ui/button";
import { ShopProductCard } from "@/components/shop/ShopProductCard";
import { Newsletter } from "@/components/shop/SiteFooter";
import { IMAGES, PRODUCTS, type Product } from "@/lib/shop-data";
import { useShop } from "@/lib/shop-store";

export const Route = createFileRoute("/")({
  head: () => ({
    meta: [
      { title: "Urban Medina — Hoodies & streetwear marocain" },
      {
        name: "description",
        content:
          "Des hoodies qui parlent pour vous. Streetwear premium, personnalisation, paiement à la livraison partout au Maroc.",
      },
      { property: "og:title", content: "Urban Medina — Hoodies & streetwear marocain" },
      {
        property: "og:description",
        content: "Hoodies graphiques, sweatshirts personnalisés, livraison partout au Maroc.",
      },
    ],
  }),
  component: Index,
});

function Index() {
  return (
    <div>
      {/* Hero */}
      <section className="relative isolate">
        <img
          src={IMAGES.hero}
          alt="Deux jeunes Marocains en hoodies oversized dans une ruelle de Casablanca"
          width={1600}
          height={1104}
          className="h-[78vh] min-h-[520px] w-full object-cover"
        />
        <div className="absolute inset-0 bg-gradient-to-t from-black/75 via-black/25 to-black/10" />
        <div className="absolute inset-0 flex items-end">
          <div className="mx-auto w-full max-w-7xl px-4 pb-14 sm:px-6">
            <p className="text-xs uppercase tracking-[0.35em] text-white/80">Nouvelle collection · Casablanca</p>
            <h1 className="mt-3 font-display text-6xl leading-[0.9] text-white sm:text-8xl">
              URBAN MEDINA
            </h1>
            <p className="mt-4 max-w-md text-lg text-white/85">Des hoodies qui parlent pour vous.</p>
            <div className="mt-7 flex flex-wrap gap-3">
              <Button asChild size="lg" variant="secondary" className="rounded-full px-8 text-sm tracking-wide">
                <Link to="/boutique">SHOP NOW</Link>
              </Button>
              <Button
                asChild
                size="lg"
                variant="outline"
                className="rounded-full border-white/70 bg-transparent px-8 text-sm tracking-wide text-white hover:bg-white hover:text-foreground"
              >
                <Link to="/personnaliser">PERSONNALISER</Link>
              </Button>
            </div>
          </div>
        </div>
      </section>

      <BelowHero />
    </div>
  );
}

const BEST = ["casablanca-oversized-hoodie", "morocco-212-hoodie", "atlas-street-hoodie", "street-football-hoodie"]
  .map((s) => PRODUCTS.find((p) => p.slug === s))
  .filter((p): p is Product => Boolean(p));

const STYLES = [
  { label: "Hoodies", tab: "hoodies", image: IMAGES.casaFront },
  { label: "Sweatshirts", tab: "sweatshirts", image: IMAGES.casaLifestyle },
  { label: "T-Shirts", tab: "tshirts", image: IMAGES.morocco },
  { label: "Personnalisés", tab: "personnalises", image: IMAGES.blank },
];

const BENEFITS = [
  { icon: BadgeCheck, title: "Qualité premium", text: "Molleton lourd jusqu'à 460g, coutures renforcées, prints durables." },
  { icon: Truck, title: "Livraison partout au Maroc", text: "24–72h dans tout le Royaume. Offerte dès 499 MAD." },
  { icon: RefreshCw, title: "Échange de taille facile", text: "Pas la bonne taille ? Échange simple sous 7 jours." },
  { icon: Banknote, title: "Paiement à la livraison", text: "Tu paies en cash à la réception. Zéro risque." },
];

const TESTIMONIALS = [
  { name: "Yassine B.", city: "Casablanca", text: "Le Casablanca Oversized est lourd, la coupe est parfaite. Livré en 48h, payé à la porte. Top." },
  { name: "Salma E.", city: "Rabat", text: "J'ai personnalisé un hoodie avec le prénom de mon frère. Impression nette, il ne le quitte plus." },
  { name: "Anas K.", city: "Marrakech", text: "Qualité au-dessus des marques que je portais avant. L'échange de taille s'est fait sans souci." },
];

const IG = [IMAGES.hero, IMAGES.casaLifestyle, IMAGES.pumpkin, IMAGES.football, IMAGES.casaBack, IMAGES.morocco];

function SectionHead({ eyebrow, title, link }: { eyebrow: string; title: string; link?: React.ReactNode }) {
  return (
    <div className="mb-8 flex items-end justify-between gap-4">
      <div className="min-w-0">
        <p className="text-xs uppercase tracking-[0.3em] text-muted-foreground">{eyebrow}</p>
        <h2 className="mt-2 font-display text-4xl leading-none sm:text-5xl">{title}</h2>
      </div>
      {link}
    </div>
  );
}

function QuickAdd({ product }: { product: Product }) {
  const { addToCart } = useShop();
  const navigate = useNavigate();
  const size = product.sizes.includes("M") ? "M" : (product.sizes[0] ?? "M");
  if (product.stock <= 0) return null;
  return (
    <button
      type="button"
      onClick={() => {
        if (product.isPersonalized) {
          void navigate({ to: "/product/$slug", params: { slug: product.slug } });
          return;
        }
        addToCart(
          { name: product.name, slug: product.slug, image: product.images[0] ?? "", price: product.price, size, color: product.colors[0] ?? "Noir" },
          { openDrawer: true },
        );
        toast.success(`Ajouté au panier ✓ · Taille ${size}`);
      }}
      className="mt-3 h-10 w-full border border-foreground text-[11px] font-semibold uppercase tracking-[0.18em] transition hover:bg-foreground hover:text-background"
    >
      Ajouter au panier
    </button>
  );
}

function BelowHero() {
  return (
    <>
      {/* 1. Best sellers */}
      <section className="mx-auto max-w-7xl px-4 py-16 sm:px-6 sm:py-24">
        <SectionHead
          eyebrow="Les plus portés"
          title="BEST SELLERS"
          link={
            <Link to="/shop" className="shrink-0 text-sm underline underline-offset-4">
              Voir tout
            </Link>
          }
        />
        <div className="grid grid-cols-2 gap-x-3 gap-y-8 sm:gap-x-5 lg:grid-cols-4">
          {BEST.map((p) => (
            <div key={p.id} className="flex min-w-0 flex-col">
              <ShopProductCard product={p} />
              <QuickAdd product={p} />
            </div>
          ))}
        </div>
      </section>

      {/* 2. Shop by style */}
      <section className="mx-auto max-w-7xl px-4 pb-16 sm:px-6 sm:pb-24">
        <SectionHead eyebrow="Catégories" title="SHOP BY STYLE" />
        <div className="grid grid-cols-2 gap-3 sm:gap-5 lg:grid-cols-4">
          {STYLES.map((s) => (
            <Link
              key={s.tab}
              to="/shop"
              search={{ categorie: s.tab }}
              className="group relative block aspect-[3/4] overflow-hidden rounded-md bg-sand"
            >
              <img src={s.image} alt={s.label} loading="lazy" className="h-full w-full object-cover transition duration-700 group-hover:scale-105" />
              <div className="absolute inset-0 bg-gradient-to-t from-black/60 via-transparent to-transparent" />
              <div className="absolute inset-x-3 bottom-3 flex items-center justify-between text-white sm:inset-x-5 sm:bottom-5">
                <span className="font-display text-2xl sm:text-3xl">{s.label}</span>
                <ArrowRight className="h-4 w-4 transition group-hover:translate-x-1" />
              </div>
            </Link>
          ))}
        </div>
      </section>

      {/* 3. New drop */}
      <section className="bg-foreground text-background">
        <div className="mx-auto grid max-w-7xl items-center gap-0 md:grid-cols-2">
          <img src={IMAGES.pumpkin} alt="Collection Casa Nights" loading="lazy" className="aspect-[4/5] w-full object-cover md:aspect-auto md:h-[640px]" />
          <div className="px-6 py-14 sm:px-12 md:py-0">
            <p className="text-xs uppercase tracking-[0.35em] opacity-70">New drop · Édition limitée</p>
            <h2 className="mt-4 font-display text-6xl leading-[0.9] sm:text-7xl">CASA NIGHTS</h2>
            <p className="mt-5 max-w-md opacity-80">
              Née des nuits de Casablanca : néons du boulevard, brise de l'Atlantique, rues qui ne dorment jamais.
              Molleton lourd, coupes amples, graphismes tonals — en quantité limitée.
            </p>
            <Button asChild size="lg" variant="secondary" className="mt-8 rounded-full px-8 text-sm tracking-wide">
              <Link to="/collections/$slug" params={{ slug: "new-drops" }}>DÉCOUVRIR LA COLLECTION</Link>
            </Button>
          </div>
        </div>
      </section>

      {/* 4. Personalisation */}
      <section className="mx-auto max-w-7xl px-4 py-16 sm:px-6 sm:py-24">
        <div className="grid items-center gap-10 md:grid-cols-2">
          <div className="order-2 md:order-1">
            <p className="text-xs uppercase tracking-[0.3em] text-muted-foreground">Personnalisation</p>
            <h2 className="mt-3 font-display text-5xl leading-[0.9] sm:text-6xl">CREATE YOUR OWN</h2>
            <p className="mt-4 text-xl">Ton hoodie. Ton message. Ton style.</p>
            <ol className="mt-6 space-y-3 text-sm text-muted-foreground">
              <li><span className="mr-3 font-semibold text-foreground">01</span>Choisis ta couleur et ta taille</li>
              <li><span className="mr-3 font-semibold text-foreground">02</span>Ajoute ton texte ou ton image</li>
              <li><span className="mr-3 font-semibold text-foreground">03</span>Place-le devant, au dos, poitrine ou manche</li>
            </ol>
            <p className="mt-6 text-sm">À partir de <span className="font-semibold">349 MAD</span> · prévisualisation en direct</p>
            <Button asChild size="lg" className="mt-6 rounded-full px-8 text-sm tracking-wide">
              <Link to="/personnaliser">PERSONNALISER MON HOODIE</Link>
            </Button>
          </div>
          <div className="order-1 overflow-hidden rounded-md bg-sand md:order-2">
            <img src={IMAGES.blank} alt="Hoodie noir prêt à personnaliser" loading="lazy" className="aspect-square w-full object-cover" />
          </div>
        </div>
      </section>

      {/* 5. Why Urban Medina */}
      <section className="border-y bg-sand">
        <div className="mx-auto max-w-7xl px-4 py-16 sm:px-6">
          <SectionHead eyebrow="Nos engagements" title="WHY URBAN MEDINA" />
          <div className="grid grid-cols-2 gap-x-4 gap-y-10 lg:grid-cols-4">
            {BENEFITS.map(({ icon: Icon, title, text }) => (
              <div key={title} className="min-w-0">
                <Icon className="h-6 w-6" strokeWidth={1.5} />
                <h3 className="mt-4 text-sm font-semibold uppercase tracking-wide">{title}</h3>
                <p className="mt-2 text-sm text-muted-foreground">{text}</p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* 6. Reviews */}
      <section className="mx-auto max-w-7xl px-4 py-16 sm:px-6 sm:py-24">
        <SectionHead eyebrow="4.8/5 · Avis vérifiés" title="ILS EN PARLENT" />
        <div className="grid gap-4 md:grid-cols-3">
          {TESTIMONIALS.map((t) => (
            <figure key={t.name} className="flex flex-col border p-6">
              <div className="flex gap-0.5" aria-label="5 étoiles sur 5">
                {Array.from({ length: 5 }).map((_, i) => (
                  <Star key={i} className="h-4 w-4 fill-foreground text-foreground" />
                ))}
              </div>
              <blockquote className="mt-4 flex-1 text-[15px] leading-relaxed">“{t.text}”</blockquote>
              <figcaption className="mt-6 text-sm">
                <span className="font-semibold">{t.name}</span>
                <span className="text-muted-foreground"> · {t.city} · Commande vérifiée</span>
              </figcaption>
            </figure>
          ))}
        </div>
      </section>

      {/* 7. Follow the movement */}
      <section className="mx-auto max-w-7xl px-4 pb-16 sm:px-6 sm:pb-24">
        <SectionHead
          eyebrow="Instagram"
          title="FOLLOW THE MOVEMENT"
          link={
            <a href="https://instagram.com/urbanmedina" target="_blank" rel="noreferrer" className="shrink-0 text-sm underline underline-offset-4">
              @urbanmedina
            </a>
          }
        />
        <div className="grid grid-cols-2 gap-2 sm:grid-cols-3 lg:grid-cols-6">
          {IG.map((img, i) => (
            <a
              key={i}
              href="https://instagram.com/urbanmedina"
              target="_blank"
              rel="noreferrer"
              className="group relative block aspect-square overflow-hidden bg-sand"
            >
              <img src={img} alt="Look Urban Medina sur Instagram" loading="lazy" className="h-full w-full object-cover transition duration-500 group-hover:scale-105" />
              <div className="absolute inset-0 grid place-items-center bg-black/0 text-white opacity-0 transition group-hover:bg-black/30 group-hover:opacity-100">
                <Instagram className="h-6 w-6" />
              </div>
            </a>
          ))}
        </div>
      </section>

      {/* 8. Newsletter */}
      <Newsletter />
    </>
  );
}
