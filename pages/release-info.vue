<template>
  <v-container class="gtdb-container">

    <v-card>

      <v-card-title class="text-h4">
        Release Information

        <v-spacer></v-spacer>

      </v-card-title>

      <!--      <v-divider></v-divider>-->

      <v-card-text class="mt-2">

        <!-- The first block/main about text -->
        <v-card
          flat
          outlined
        >
          <v-card-title class="text-h5">
            GTDB Release Cycle
          </v-card-title>

          <v-card-text class="text--primary">
            <v-row>
              <v-col cols="12" md="7">
                <p>
                  GTDB releases follow an annual cycle with four phases. Each cycle
                  produces an updated GTDB taxonomy and a matching GTDB-Tk reference
                  data package:
                </p>
                <ol>
                  <li>Bioinformatic processing (Sep-Dec). A release starts by downloading
                    the bacterial and archaeal genome assemblies from the <a href="https://www.ncbi.nlm.nih.gov/datasets/genome/" target="_blank">NCBI Genome
                    Assembly DB</a>. New
                    genomes are quality-checked, marker genes are found, genomes are
                    grouped into species clusters by ANI around representative genomes,
                    and reference trees are built from concatenated marker proteins.</li>
                  <li>
                    Manual curation (Jan–Mar). Curators review the reference trees and
                    proposed taxonomic changes. This includes splitting polyphyletic
                    groups, normalizing ranks, adding newly published names, and assigning
                    placeholder names to groups that have no name yet.
                  </li>
                  <li>
                    New release (Apr). The taxonomy, trees, and genome metadata go
                    public on the GTDB website, and the GTDB-Tk reference data for the
                    same release comes out with them so users can classify their own
                    genomes against it.
                  </li>
                  <li>
                    Workflow improvement (May–Aug). The pipeline, software, and methods
                    are refined before the next snapshot is taken.
                  </li>
                </ol>
              </v-col>
              <v-col cols="12" md="5" align-self="center">
                <div class="d-flex justify-center">
                  <ImgToggle
                    :full="require('~/assets/images/about/about-release-cycle.png')"
                    :preview="require('~/assets/images/about/about-release-cycle.png')"
                    alt="GTDB release cycle"
                    preview-max-height="500px"
                    preview-max-width="500px"
                  />
                </div>
              </v-col>
            </v-row>

          </v-card-text>
        </v-card>

        <!-- The second block/main about text -->
        <v-card
          flat
          outlined
          class="mt-5"
        >
          <v-card-title class="text-h5">
            Submitting Genomes to GTDB
          </v-card-title>
          <v-card-text class="text--primary">
            <p>
              GTDB has no submission system of its own. Its genomes come from the
              bacterial and archaeal assemblies in NCBI’s genome assembly database
              (GenBank and RefSeq). Researchers can deposit their genomes in any of
              the three International Nucleotide Sequence Database Collaboration
              (INSDC) repositories: NCBI GenBank, ENA (EMBL-EBI), or DDBJ. The three
              exchange data daily, so an assembly deposited in ENA or DDBJ is given
              a GenBank assembly accession (GCA_) and shows up in NCBI. Any public
              INSDC genome assembly will be considered for the next GTDB release.
            </p>
            <p>
              Three conditions apply:
            </p>
            <ol>
              <li>Deposit an assembly, not just reads. Raw reads in SRA/ENA, or loose
                sequences without an assembly accession, won’t be picked up.</li>
              <li>
                Make it public before the snapshot. GTDB takes its snapshot of NCBI
                when a release starts in September. A genome made public after that
                waits for the next release.
              </li>
              <li>
                Pass GTDB’s quality checks. Genomes have to meet thresholds for
                completeness, contamination, and assembly quality. Low-quality
                metagenome-assembled genomes (MAGs) and contaminated assemblies are
                filtered out even if they’re in NCBI. The GTDB QC criteria can be
                found <NuxtLink to="/faq#what-criteria-are-used-to-select-genomes-for-inclusion-in-the-gtdb">here</NuxtLink>.
              </li>
            </ol>

          </v-card-text>
        </v-card>

      </v-card-text>
    </v-card>

  </v-container>
</template>

<script lang="ts">
import Vue from 'vue'
import ImgToggle from "~/components/layout/ImgToggle.vue";

export default Vue.extend({
  components: {ImgToggle},
  head() {
    return {
      title: 'Release Info',
      meta: [
        {
          hid: 'description',
          name: 'description',
          content: `Information about the GTDB release cycle.`
        },
        {
          hid: 'keywords',
          name: 'keywords',
          content: `release, info, gtdb, taxonomy`
        }
      ]
    }
  },
  mounted() {
  }
})
</script>

<style scoped>

</style>
