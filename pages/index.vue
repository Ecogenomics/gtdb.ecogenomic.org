<template>

  <!-- Default container for all content on the main page -->
  <div class="fill-height w-100 d-flex flex-column align-stretch">

    <!-- Main content -->
    <div
      ref="gtdbmain"
      class="gtdb-main d-flex w-100 flex-grow-1 flex-column"
      :class="{ 'is-december': isDecember }"
      style="min-height: 200px;"
    >

      <!-- First row -->
      <div class="d-flex flex-column">
        <!-- hideAfter and formatTime are in UTC e.g. "2026-07-10T09:00:00Z" -->
<!--        <NotifyBar uid="ardc-maintenance-2026-07-10" hideAfter="2026-07-10T12:00:00Z">-->
<!--          *** Our hosting provider will perform maintenance between {{ formatTime("2026-07-10T05:00:00Z") }} and {{ formatTime("2026-07-10T09:00:00Z") }}. The website will be unavailable during this time. ***-->
<!--        </NotifyBar>-->
<!--        <NotifyBar uid="db-outage-2026-09-01">-->
<!--          *** The database is currently unavailable due to an unexpected issue with our host. We expect to have this resolved by 2026-09-02 ***-->
<!--        </NotifyBar>-->
        <NotifyBarApiStatus />
        <NotifyBar uid="r232">
          *** GTDB Release 232 is now available 🎉 ***
        </NotifyBar>
      </div>

      <!-- First row -->
      <div class="d-flex mt-5 mx-5">

        <!-- Top left -->
        <div class="d-flex w-50 align-self-start">
          <GtdbRankHistogram
            :c="nBacC"
            :f="nBacF"
            :g="nBacG"
            :o="nBacO"
            :p="nBacP"
            :s="nBacS"
            :total="nBacTot"
            d="Bacteria"
          >
          </GtdbRankHistogram>
        </div>

        <!-- Top right (logos stacked vertically) -->
        <div class="d-flex w-50">
          <div class="logo-stack logo-stack-right ml-auto mb-auto">
            <div class="logo-item logo-item-uq">
              <UqLogo/>
            </div>
            <div class="logo-item logo-item-aau">
              <AAULogo/>
            </div>
            <div class="logo-item logo-item-elixir">
              <ElixirLogo/>
            </div>
          </div>
        </div>

      </div>

      <!-- Middle row -->
      <div class="d-flex flex-column flex-grow-1 mx-5">
        <div class="d-flex my-auto flex-column">
          <p class="gtdbSecond title-second text-center mb-0">Welcome to GTDB</p>
          <p class="gtdbHeader title-primary text-center mb-0">GENOME TAXONOMY DATABASE</p>
          <p class="gtdbSecond title-second text-center mb-0">{{ nGenomes.toLocaleString() }} genomes</p>
          <p class="gtdbSecond title-second text-center mb-0">Release {{ releaseVer }} ({{ releaseDate }})</p>
        </div>

      </div>

      <!-- Bottom row -->
      <div class="d-flex mb-5 mx-5">

        <!-- Bottom left (logos stacked vertically) -->
        <div class="d-flex w-50">
          <div class="logo-stack logo-stack-left mr-auto mt-auto">
            <div class="logo-item logo-item-ace">
              <AceLogo/>
            </div>
            <div class="logo-item logo-item-arc">
              <ArcLogo/>
            </div>
          </div>
        </div>

        <!-- Bottom right -->
        <div class="d-flex w-50 align-self-end">
          <GtdbRankHistogram
            :c="nArcC"
            :f="nArcF"
            :g="nArcG"
            :o="nArcO"
            :p="nArcP"
            :s="nArcS"
            :total="nArcTot"
            d="Archaea"
          ></GtdbRankHistogram>
        </div>

      </div>

    </div>

    <!-- Right column (twitter) -->
    <!--    <div class="d-flex w-md-20 flex-grow-0 flex-column fill-height" style="background-color: #f7f9f9 !important">-->
    <!--      <TwitterTimeline style="max-height: 90vh; overflow: auto;"></TwitterTimeline>-->
    <!--    </div>-->

    <!-- Twitter footer -->
<!--    <div class="d-block" style="height: 40px;">-->
<!--      <TwitterFooter/>-->
<!--    </div>-->
    <!-- Bluesky footer -->
    <div class="d-block" style="height: 40px;">
      <BlueskyFooter/>
    </div>

  </div>

</template>

<script lang="ts">
import Vue from 'vue'
import AceLogo from "~/components/layout/AceLogo.vue";
import ArcLogo from "~/components/layout/ArcLogo.vue";
import UqLogo from "~/components/layout/UqLogo.vue";
import AAULogo from "~/components/layout/AAULogo.vue";
import TwitterTimeline from "~/components/layout/TwitterTimeline.vue";
import GtdbRankHistogram from "~/components/index/GtdbRankHistogram.vue";
import NotifyBar from "~/components/index/NotifyBar.vue";
import TwitterFooter from "~/components/layout/TwitterFooter.vue";
import BlueskyFooter from "~/components/layout/BlueskyFooter.vue";
import {formatMaintenanceTime} from "~/assets/ts/common";
import NotifyBarApiStatus from "~/components/index/NotifyBarApiStatus.vue";
import ElixirLogo from "~/components/layout/ElixirLogo.vue";

export default Vue.extend({
  components: {
    ElixirLogo,
    NotifyBarApiStatus,
    AAULogo,
    ArcLogo, TwitterFooter,BlueskyFooter, GtdbRankHistogram, TwitterTimeline, UqLogo, AceLogo, NotifyBar},
  head() {
    return {
      title: 'Genome Taxonomy Database',
      meta: [
        {
          hid: 'description',
          name: 'description',
          content: 'The Genome Taxonomy Database (GTDB) is an initiative to establish a standardised microbial taxonomy based on genome phylogeny.'
        },
        {
          hid: 'keywords',
          name: 'keywords',
          content: `gtdb, gtdb-tk, gtdbtk, genome taxonomy database, taxonomy, phylogeny, bacteria, archaea, genomes, genome, taxonomic, classification, classification, tree, trees, tree of life, phylogenetic, phylogenetic tree, phylogenetic trees, phylogenetic tree of life`
        }
      ],
    }
  },
  data: () => ({
    isDecember: false,
    /* Bacterial stats */
    nBacTot: 878998,
    nBacS: 189801,
    nBacG: 34834,
    nBacF: 6026,
    nBacO: 2164,
    nBacC: 572,
    nBacP: 162,

    /* Archaeal stats */
    nArcTot: 22343,
    nArcS: 10122,
    nArcG: 2669,
    nArcF: 699,
    nArcO: 179,
    nArcC: 69,
    nArcP: 24,

    /* Summary stats */
    nGenomes: 901341,
    releaseVer: '11-RS232',
    releaseDate: '15th April 2026',
  }),
  mounted() {
    this.isDecember = new Date().getMonth() === 11
  },
  methods: {
    formatTime(isoString: string) {
      return formatMaintenanceTime(isoString)
    }
  }
})
</script>

<style scoped>
.gtdb-main {
  background: url('~/assets/images/bg-lake-tree/bg-lake-tree.jpg') no-repeat center;
  background-size: cover;
  transition: all 0.25s ease-out;
}

.gtdb-main.is-december {
  background-image: url('~/assets/images/bg-xmas-tree/bg-xmas-tree.jpg');
}

.gtdbHeader {
  font-family: Bebas, serif;
  font-weight: bold;
  color: white;
}

.gtdbSecond {
  color: white;
}

/* Vertically stacked logos in the corners of the main page.
   Each logo is sized by width (relative to the widest logo in its stack),
   with the height following from the aspect ratio of its SVG. */
.logo-stack {
  display: flex;
  flex-direction: column;
  width: 100%;
}

.logo-stack-right {
  max-width: 260px; /* width of the UQ logo */
  align-items: flex-end;
}

.logo-stack-left {
  max-width: 290px; /* width of the ARC logo */
  align-items: flex-start;
}

.logo-item {
  margin-bottom: 14px;
}

.logo-item:last-child {
  margin-bottom: 0;
}

.logo-item-uq {
  width: 100%;
  aspect-ratio: 204.09 / 53.58;
}

/* 75% of the UQ logo */
.logo-item-aau {
  width: 75%;
  aspect-ratio: 195.22 / 57;
}

/* 75% of the AAU logo */
.logo-item-elixir {
  width: 56.25%;
  aspect-ratio: 367.16 / 228.22;
}

.logo-item-arc {
  width: 100%;
  aspect-ratio: 250.7 / 56;
}

/* 50% of the ARC logo */
.logo-item-ace {
  width: 50%;
  aspect-ratio: 1445.49 / 1037.35;
}

/* Pin each logo to the outer edge of its stack */
.logo-stack-right ::v-deep .logo {
  background-position: top right;
}

.logo-stack-left ::v-deep .logo {
  background-position: bottom left;
}

@media (max-width: 767px) {
  .logo-stack-right {
    max-width: 160px;
  }

  .logo-stack-left {
    max-width: 180px;
  }

  .logo-item {
    margin-bottom: 8px;
  }
}

@media (max-width: 575px) {
  .title-primary {
    font-size: 22px;
  }

  .title-second {
    font-size: 12px;
  }
}

@media (min-width: 576px) and (max-width: 767px) {
  .title-primary {
    font-size: 48px;
  }

  .title-second {
    font-size: 18px;
  }
}

@media (min-width: 768px) and (max-width: 991px) {
  .title-primary {
    font-size: 48px;
  }

  .title-second {
    font-size: 18px;
  }
}

@media (min-width: 992px) and (max-width: 1199px) {
  .title-primary {
    font-size: 62px;
  }

  .title-second {
    font-size: 21px;
  }
}

@media (min-width: 1200px) {
  .title-primary {
    font-size: 62px;
  }

  .title-second {
    font-size: 21px;
  }
}


</style>
