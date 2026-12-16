<template>
    <!-- <div class="content-header">
        <div class="container">
            <div class="row mb-2 justify-content-md-center"> -->
    <!-- <div class="col-sm-6">
                    <h1 class="m-0"> Rekapitulasi Tahun <strong> {{ year }}</strong></h1>
                </div>
                <div class="col-sm-6">
                    <ol class="breadcrumb float-sm-right">
                        <li class="breadcrumb-item"><a href="#">Survey IKM</a></li>
                        <li class="breadcrumb-item"><a href="#">Rekapitulasi</a></li>
                        <li class="breadcrumb-item active">Index</li>
                    </ol>
                </div> -->
    <!-- <div class="col-12 text-center justify-content-center">
                    <h5 style="text-transform: uppercase; margin: 0 !important;">
                        Rekapitulasi Data Survey Kepuasan Masyarakat Per Layanan
                    </h5>
                    <h5 style="text-transform: uppercase; margin: 0 !important;">
                        KANTOR KEMENTERIAN AGAMA KABUPATEN PESISIR SELATAN TAHUN {{ year }}
                    </h5>
                  
                </div> -->
    <!-- </div>
        </div>
    </div> -->

    <div class="content pt-5">
        <div class="container">


            <!--  -->


            <!--  -->

            <div class="row justify-content-md-center">

                <div class="col-lg">

                    <div class="card">

                        <div class="card-body">

                            <div class="col-12 text-center justify-content-center">
                                <h4 style="text-transform: uppercase; margin: 0 !important;">
                                    <span v-if="tipe_survey === 'ikm'">Indeks Kepuasan Masyarakat</span>
                                    <span v-if="tipe_survey === 'ipk'" style="color:maroon;">Indeks Persepsi Korupsi</span>
                                    <br> Rekapitulasi Data Hasil Survey Per Unsur
                                </h4>
                                <h4 style="text-transform: uppercase;">
                                    KANTOR KEMENTERIAN AGAMA KABUPATEN PESISIR SELATAN TAHUN {{ year }}
                                </h4>

                            </div>

                            <div class="col-12">

                                <table class="table table-hover table-bordered well wells dataTable no-footer"
                                    style="font-size: small;">
                                    <thead>
                                        <tr>
                                            <th class="text-center fontsmaller smallfont">No</th>
                                            <th class="text-center fontsmaller smallfont">Unsur</th>
                                            <th class="text-center fontsmaller smallfont">Jumlah Pertanyaan</th>
                                            <th class="text-center fontsmaller smallfont">Total Nilai</th>
                                            <th class="text-center fontsmaller smallfont">Nilai Rerata Unsur</th>
                                            <th class="text-center fontsmaller smallfont">Nilai Rerata Tertimbang Unsur</th>
                                        </tr>
                                    </thead>

                                    <tbody>
                                        <tr v-for="recap in factored_recapitulation" :key="recap.key">
                                            <td class="text-center">{{ recap.key }}</td>
                                            <td>{{ recap.unsur }}</td>
                                            <td class="text-center">1</td>
                                            <td class="text-center">{{ recap.summed }}</td>
                                            <td class="text-center">{{ recap.average }}</td>
                                            <td class="text-center">{{ recap.weighted_average }}</td>
                                        </tr>
                                        <tr>
                                            <td colspan="5" class="text-right font-weight-bold">Indeks Survey Kepuasan
                                                Masyarakat</td>
                                            <td class="text-center font-weight-bold">{{ nilai_sikm }}</td>
                                        </tr>
                                        <tr>
                                            <td colspan="5" class="text-right font-weight-bold">Konversi</td>
                                            <td class="text-center font-weight-bold">{{ konversi }}</td>
                                        </tr>
                                        <tr>
                                            <td colspan="5" class="text-right font-weight-bold">Mutu Pelayanan</td>
                                            <td class="text-center font-weight-bold">{{ mutu_pelayanan }}</td>
                                        </tr>
                                    </tbody>

                                </table>

                            </div>

                        </div>
                    </div>

                </div>


            </div>

            <!--  -->
            <div class="row justify-content-md-center">

                <div class="col-lg">

                    <div class="card">

                        <div class="card-body">

                            <div class="col-12 text-center justify-content-center">
                                <h4 style="text-transform: uppercase; margin: 0 !important;">
                                    <span v-if="tipe_survey === 'ikm'">Indeks Kepuasan Masyarakat</span>
                                    <span v-if="tipe_survey === 'ipk'" style="color: maroon;">Indeks Persepsi Korupsi</span>
                                    <br> Rangkuman Hasil per Unsur
                                </h4>
                                <h4 style="text-transform: uppercase;">
                                    KANTOR KEMENTERIAN AGAMA KABUPATEN PESISIR SELATAN TAHUN {{ year }}
                                </h4>

                            </div>

                            <div class="col-12">

                                <table class="table table-hover table-bordered well wells dataTable no-footer"
                                    style="font-size: small;">
                                    <thead>
                                        <tr>
                                            <th colspan="4" class="text-center text-uppercase abu-abu-gelap"
                                                style="padding:5px;">
                                                <h4 style="margin:0">Jenis Pelayanan yang dinilai</h4>
                                            </th>
                                            <th colspan="4" class="text-center text-uppercase abu-abu" style="padding:5px;">
                                                <h4 style="margin:0">Semua Jenis Pelayanan</h4>
                                            </th>

                                        </tr>
                                        <tr>
                                            <th colspan="4" class="text-center text-uppercase abu-abu-gelap"
                                                style="padding:5px;">
                                                <h4 style="margin:0">Tahun Penilaian</h4>
                                            </th>
                                            <th colspan="4" class="text-center text-uppercase abu-abu" style="padding:5px;">
                                                <h4 style="margin:0">2023</h4>
                                            </th>
                                        </tr>
                                        <tr>
                                            <th rowspan="9" colspan="4" class="text-center text-uppercase centered"
                                                style="padding:5px;">
                                                <h1 style="margin:0; font-size: 137px !important;">{{ konversi }}</h1>
                                                <h4 style="margin:0">{{ mutu_pelayanan }}</h4>
                                            </th>
                                            <th colspan="4" class="text-center text-uppercase abu-abu-gelap"
                                                style="padding:5px;">
                                                Ringkasan Responden</th>
                                        </tr>
                                        <tr>
                                            <th class="marginpadding-minimal centered abu-abu-gelap" colspan="2">Jumlah Responden</th>
                                            <th class="marginpadding-minimal centered" colspan="2">{{
                                                rangkuman_responden.total_responden }} orang</th>
                                        </tr>

                                        <tr v-for="(value, name) in gender" :key="name">
                                            <th class="marginpadding-minimal centered abu-abu-gelap" rowspan="2" colspan="2"
                                                v-if="name === 'Laki-laki'">Jenis Kelamin</th>
                                            <th class="marginpadding-minimal abu-abu">{{ name }}</th>
                                            <th class="marginpadding-minimal righted">{{ value }} orang</th>
                                        </tr>


                                        <tr v-for="(value, name) in age" :key="name">
                                            <th class="marginpadding-minimal centered abu-abu-gelap" rowspan="5" colspan="2"
                                                v-if="name === 'Dibawah 20 Tahun'">
                                                Umur</th>
                                            <th class="marginpadding-minimal abu-abu">{{ name }}</th>
                                            <th class="marginpadding-minimal righted">{{ value }} orang</th>
                                        </tr>
                                        <tr>
                                            <th class="centered marginpadding-minimal abu-abu-gelap" rowspan="2" colspan="2">Pekerjaan
                                            </th>
                                            <th class="centered marginpadding-minimal abu-abu" v-for="(value, name) in work"
                                                :key="name">
                                                {{ name }}
                                            </th>

                                        </tr>
                                        <tr>
                                            <th class="centered marginpadding-minimal" v-for="(value, name) in work"
                                                :key="name">
                                                {{ value }} orang
                                            </th>
                                        </tr>

                                        <tr>
                                            <th class="centered marginpadding-minimal abu-abu-gelap" rowspan="2">Pendidikan
                                            </th>
                                            <th class="centered marginpadding-minimal abu-abu"
                                                v-for="(value, name) in education" :key="name">
                                                {{ name }}
                                            </th>

                                        </tr>
                                        <tr>
                                            <th class="centered marginpadding-minimal" v-for="(value, name) in education"
                                                :key="name">
                                                {{ value }} orang
                                            </th>
                                        </tr>
                                    </thead>



                                </table>

                            </div>

                        </div>
                    </div>

                </div>


            </div>
            <!--  -->


            <div class="row justify-content-md-center">

                <div class="col-lg">

                    <div class="card">

                        <div class="card-body">

                            <div class="col-12 text-center justify-content-center">
                                <h4 style="text-transform: uppercase; margin: 0 !important;">
                                    <span v-if="tipe_survey === 'ikm'">Indeks Kepuasan Masyarakat</span>
                                    <span v-if="tipe_survey === 'ipk'" style="color:maroon;">Indeks Persepsi Korupsi</span>
                                    <br> Rekapitulasi Data Hasil Survey Per Layanan
                                </h4>
                                <h4 style="text-transform: uppercase;">
                                    KANTOR KEMENTERIAN AGAMA KABUPATEN PESISIR SELATAN TAHUN {{ year }}
                                </h4>

                            </div>

                            <div class="col-12" @click="onAksiClick">
                                <DataTable :columns="columns" :data="data"
                                    class="table table-hover table-bordered well wells" width="100%"
                                    :options="{ order: false, sort: false, paging: true, searching: false, info: false }"
                                    style="font-size:small !important; background-color: #fff;">
                                    <thead>
                                        <tr>
                                            <th>No</th>
                                            <th width="35%" class="fontsmaller">Nama Layanan</th>
                                            <th class="text-center fontsmaller">Index Pelayanan</th>
                                            <th>Konversi</th>
                                            <th>Mutu Pelayanan</th>
                                            <th>Jumlah Responden</th>
                                            <th width="15%">Aksi</th>
                                        </tr>
                                    </thead>
                                    <tbody>

                                    </tbody>
                                </DataTable>
                            </div>

                        </div>
                    </div>




                    <!-- <div class="card">
        <div class="card-header">
            <h4 class="card-title m-0">Rekapitulasi Tahun <strong> {{ year }}</strong></h4>
        </div>

        <div class="card-body" style="overflow-x:auto;">

            <DataTable :columns="columns" :data="data" class="table table-hover table-bordered well wells"
                width="100%" :options="{ order: false, sort: false, paging: false, searching: false }"
                style="font-size:small !important;">
                <thead>
                    <tr>
                        <th>No</th>
                        <th width="35%" class="fontsmaller">Nama Layanan</th>
                        <th class="text-center fontsmaller">Nilai Index Pelayanan</th>
                        <th>Konversi</th>
                        <th>Mutu Pelayanan</th>
                        <th>Jumlah Responden</th>
                        <th width="15%">Aksi</th>
                    </tr>
                </thead>
                <tbody>

                </tbody>
            </DataTable>

        </div>
    </div> -->
                </div>


            </div>

            <div class="row justify-content-md-center">
                <div class="col-lg">

                    <div class="card">
                        <div class="card-body">
                            <button type="button" class="btn btn-primary p2 m-2">
                                <a class="text-white" :href="'/api/cetak_tabulasi/'+ tipe_survey + '/' + year" target="_blank"
                                    rel="noopener noreferrer">Cetak Tabulasi Data</a>
                            </button>
                            <button type="button" class="btn btn-secondary p2 m-2">
                                <a class="text-white" :href="'/api/cetak_hasil/'+ tipe_survey + '/' + year" target="_blank"
                                    rel="noopener noreferrer">Cetak Hasil</a>
                            </button>

                           
                        </div>
                    </div>

                </div>
            </div>


            <div class="row">
                <div class="col-lg">
                    <div class="card">
                        <div class="card-header">
                            <h4 class="card-title m-0">Rekapitulasi per <strong>Seksi Unit</strong></h4>
                            <a :href="calcurl + year">Sinkronkan</a>
                        </div>
                    </div>

                  


                    <div class="mb-3 text-center row">
                        <div class="col-md-3" v-for="item in dataunit" :key="item.id_unit_rekap_triwulan">
                            <div class="card mb-4 shadow-sm">
                                <div class="card-header" style="height: 80px !important;">
                                    <h4 class="my-0 font-weight-normal" style="font-size: smaller !important;">{{ item.unit.name }}</h4>
                                </div>
                                <div class="card-body">
                                    <h1>{{ item.konversi }}</h1>
                                    <h3>{{ item.mutu_pelayanan }}</h3>
                                </div>
                            </div>
                        </div>


                    </div>




                </div>
            </div>

            <!-- <div class="row">

                        <div class="card col-md-3" v-for="item in dataunit" :key="item.id_unit_rekap_triwulan">
                            <div class="card-header">
                                <h4 class="my-0 font-weight-normal">{{ item.unit.name }}</h4>
                            </div>
                        </div>

                    </div> -->
            <!-- <h1 class="card-title pricing-card-title">$0 <small class="text-muted">/ mo</small></h1> -->

        </div>

        <!-- Modal Detail Layanan -->
        <div v-if="detailModal.show" class="dl-backdrop" @click.self="closeDetail">
            <div class="dl-dialog" role="dialog" aria-modal="true" aria-labelledby="dl-title">

                <div class="dl-header">
                    <div>
                        <div class="dl-sub">
                            <span v-if="tipe_survey === 'ikm'">Indeks Kepuasan Masyarakat</span>
                            <span v-if="tipe_survey === 'ipk'" style="color: maroon;">Indeks Persepsi Korupsi</span>
                            &middot; Tahun {{ year }}
                        </div>
                        <h5 id="dl-title" class="dl-title">{{ detailModal.nama }}</h5>
                        <div class="dl-sub" v-if="detailModal.data && detailModal.data.layanan.unit">
                            {{ detailModal.data.layanan.unit }}
                        </div>
                    </div>
                    <button type="button" class="dl-close" aria-label="Tutup" @click="closeDetail">&times;</button>
                </div>

                <div class="dl-body">

                    <div v-if="detailModal.loading" class="text-center py-5">Memuat data...</div>

                    <div v-else-if="detailModal.error" class="text-center py-5" style="color: #dc3545;">
                        {{ detailModal.error }}
                    </div>

                    <div v-else-if="detailModal.data">

                        <!-- Ringkasan -->
                        <div class="dl-cards">
                            <div class="dl-card">
                                <div class="dl-card-label">Index Pelayanan</div>
                                <div class="dl-card-value">{{ detailModal.data.index_pelayanan }}</div>
                            </div>
                            <div class="dl-card">
                                <div class="dl-card-label">Konversi</div>
                                <div class="dl-card-value">{{ detailModal.data.konversi }}</div>
                            </div>
                            <div class="dl-card">
                                <div class="dl-card-label">Mutu Pelayanan</div>
                                <div class="dl-card-value dl-card-value-sm">{{ detailModal.data.mutu_pelayanan }}</div>
                            </div>
                            <div class="dl-card">
                                <div class="dl-card-label">Jumlah Responden</div>
                                <div class="dl-card-value">{{ detailModal.data.total_responden }}</div>
                            </div>
                        </div>

                        <div v-if="detailModal.data.total_responden === 0" class="text-center py-4 text-muted">
                            Belum ada responden (status approved) untuk layanan ini pada tahun {{ year }}.
                        </div>

                        <div v-else>

                            <!-- Per Unsur -->
                            <h6 class="dl-section">Rekapitulasi per Unsur</h6>
                            <div class="dl-scroll">
                                <table class="table table-bordered table-sm dl-table">
                                    <thead>
                                        <tr>
                                            <th rowspan="2" class="text-center">No</th>
                                            <th rowspan="2" class="text-center">Unsur</th>
                                            <th rowspan="2" class="text-center">Total Nilai</th>
                                            <th rowspan="2" class="text-center">Nilai Rerata Unsur</th>
                                            <th rowspan="2" class="text-center">Nilai Rerata Tertimbang</th>
                                            <th rowspan="2" class="text-center">Konversi</th>
                                            <th colspan="4" class="text-center">Sebaran Jawaban (orang)</th>
                                        </tr>
                                        <tr>
                                            <th class="text-center">Skor 1</th>
                                            <th class="text-center">Skor 2</th>
                                            <th class="text-center">Skor 3</th>
                                            <th class="text-center">Skor 4</th>
                                        </tr>
                                    </thead>
                                    <tbody>
                                        <tr v-for="recap in detailModal.data.factored_recapitulation" :key="recap.key">
                                            <td class="text-center">{{ recap.key }}</td>
                                            <td>{{ recap.unsur }}</td>
                                            <td class="text-center">{{ recap.summed }}</td>
                                            <td class="text-center">{{ recap.average }}</td>
                                            <td class="text-center">{{ recap.weighted_average }}</td>
                                            <td class="text-center">{{ recap.weighted }}</td>
                                            <td class="text-center">{{ recap.distribusi[1] }}</td>
                                            <td class="text-center">{{ recap.distribusi[2] }}</td>
                                            <td class="text-center">{{ recap.distribusi[3] }}</td>
                                            <td class="text-center">{{ recap.distribusi[4] }}</td>
                                        </tr>
                                        <tr>
                                            <td colspan="4" class="text-right font-weight-bold">Total Nilai Rerata Tertimbang</td>
                                            <td class="text-center font-weight-bold">{{ detailModal.data.nilai_unsur }}</td>
                                            <td colspan="5"></td>
                                        </tr>
                                    </tbody>
                                </table>
                            </div>

                            <!-- Per Triwulan -->
                            <div v-if="detailModal.data.per_triwulan && detailModal.data.per_triwulan.length">
                                <h6 class="dl-section">Rincian per Triwulan</h6>
                                <div class="dl-scroll">
                                    <table class="table table-bordered table-sm dl-table">
                                        <thead>
                                            <tr>
                                                <th class="text-center">Triwulan</th>
                                                <th class="text-center">Jumlah Responden</th>
                                                <th class="text-center">Index Pelayanan</th>
                                                <th class="text-center">Konversi</th>
                                                <th class="text-center">Mutu Pelayanan</th>
                                            </tr>
                                        </thead>
                                        <tbody>
                                            <tr v-for="tw in detailModal.data.per_triwulan" :key="tw.triwulan">
                                                <td class="text-center">Triwulan {{ romawi[tw.triwulan] }}</td>
                                                <td class="text-center">{{ tw.jumlah_responden }}</td>
                                                <td class="text-center">{{ tw.jumlah_responden ? tw.index_pelayanan : '-' }}</td>
                                                <td class="text-center">{{ tw.jumlah_responden ? tw.konversi : '-' }}</td>
                                                <td class="text-center">{{ tw.mutu_pelayanan }}</td>
                                            </tr>
                                        </tbody>
                                    </table>
                                </div>
                            </div>

                            <!-- Rangkuman Hasil (model sama dengan cetak_hasil) -->
                            <h6 class="dl-section">Rangkuman Hasil</h6>
                            <div class="dl-scroll">
                                <table class="table table-bordered table-sm dl-hasil" style="font-size: small;">
                                    <thead>
                                        <tr>
                                            <th colspan="4" class="text-center text-uppercase abu-abu-gelap"
                                                style="padding:5px;">
                                                <h6 style="margin:0">Jenis Pelayanan yang dinilai</h6>
                                            </th>
                                            <th colspan="4" class="text-center text-uppercase abu-abu" style="padding:5px;">
                                                <h6 style="margin:0">{{ detailModal.data.layanan.name }}</h6>
                                            </th>
                                        </tr>

                                        <tr>
                                            <th colspan="4" class="text-center text-uppercase abu-abu-gelap"
                                                style="padding:5px;">
                                                <h6 style="margin:0">Tahun Penilaian</h6>
                                            </th>
                                            <th colspan="4" class="text-center text-uppercase abu-abu" style="padding:5px;">
                                                <h6 style="margin:0">
                                                    {{ year }}
                                                    <span v-if="detailModal.data.quarter">Triwulan {{
                                                        romawi[detailModal.data.quarter] }}</span>
                                                </h6>
                                            </th>
                                        </tr>

                                        <tr>
                                            <th rowspan="9" colspan="4" class="text-center text-uppercase centered"
                                                style="padding:5px;">
                                                <h1 style="margin:0; font-size: 40px !important;">{{ detailModal.data.konversi }}</h1>
                                                <h6 style="margin:0">{{ detailModal.data.mutu_pelayanan }}</h6>
                                            </th>
                                            <th colspan="4" class="text-center text-uppercase abu-abu-gelap"
                                                style="padding:5px;">
                                                Ringkasan Responden</th>
                                        </tr>

                                        <tr>
                                            <th class="marginpadding-minimal centered fontsmaller abu-abu-gelap">
                                                Jumlah Responden</th>
                                            <th class="marginpadding-minimal centered fontsmaller" colspan="3">{{
                                                detailModal.data.rangkuman_responden.total_responden }} orang</th>
                                        </tr>

                                        <tr v-for="(value, name) in detailModal.data.rangkuman_responden.gender"
                                            :key="'gender-' + name">
                                            <th v-if="name === 'Laki-laki'"
                                                class="marginpadding-minimal centered fontsmaller abu-abu-gelap"
                                                rowspan="2">Jenis Kelamin</th>
                                            <th class="marginpadding-minimal abu-abu fontsmaller" colspan="2">{{ name }}</th>
                                            <th class="marginpadding-minimal righted fontsmaller">{{ value }} orang</th>
                                        </tr>

                                        <tr v-for="(value, name) in detailModal.data.rangkuman_responden.age"
                                            :key="'age-' + name">
                                            <th v-if="name === 'Dibawah 20 Tahun'"
                                                class="marginpadding-minimal centered fontsmaller abu-abu-gelap"
                                                rowspan="5">Umur</th>
                                            <th class="marginpadding-minimal abu-abu fontsmaller" colspan="2">{{ name }}</th>
                                            <th class="marginpadding-minimal righted fontsmaller">{{ value }} orang</th>
                                        </tr>

                                        <tr>
                                            <th class="centered fontsmaller marginpadding-minimal abu-abu-gelap"
                                                rowspan="2">Pekerjaan</th>
                                            <th v-for="(value, name) in detailModal.data.rangkuman_responden.work"
                                                :key="'work-h-' + name"
                                                class="centered fontsmaller marginpadding-minimal abu-abu"
                                                :colspan="name === 'Lainnya' ? 2 : 1">
                                                {{ name }}
                                            </th>
                                        </tr>
                                        <tr>
                                            <th v-for="(value, name) in detailModal.data.rangkuman_responden.work"
                                                :key="'work-v-' + name" class="centered fontsmaller marginpadding-minimal"
                                                :colspan="name === 'Lainnya' ? 2 : 1">
                                                {{ value }} orang
                                            </th>
                                        </tr>

                                        <tr>
                                            <th class="centered fontsmaller marginpadding-minimal abu-abu-gelap"
                                                rowspan="2">Pendidikan</th>
                                            <th v-for="(value, name) in detailModal.data.rangkuman_responden.education"
                                                :key="'edu-h-' + name"
                                                class="centered fontsmaller marginpadding-minimal abu-abu">
                                                {{ name }}
                                            </th>
                                        </tr>
                                        <tr>
                                            <th v-for="(value, name) in detailModal.data.rangkuman_responden.education"
                                                :key="'edu-v-' + name" class="centered fontsmaller marginpadding-minimal">
                                                {{ value }} orang
                                            </th>
                                        </tr>
                                    </thead>
                                </table>
                            </div>

                        </div>
                    </div>
                </div>

                <div class="dl-footer">
                    <a class="btn-aksi-layanan btn-aksi-cetak" target="_blank" rel="noopener noreferrer"
                        :href="'/api/cetak_tabulasi_layanan/' + tipe_survey + '/' + year + '/' + detailModal.id_layanan">Cetak
                        Tabulasi</a>
                    <button type="button" class="dl-btn-close" @click="closeDetail">Tutup</button>
                </div>
            </div>
        </div>
    </div>
</template>
  
<script>
import GuestService from '../services/guest.service';
import Form from 'vform';
import Swal from 'sweetalert2';
// import DataTable from 'datatables.net-vue3'
import Select from 'datatables.net-select';


import DataTable from 'datatables.net-vue3';
import DataTableBs5 from 'datatables.net-bs5';
DataTable.use(Select);
DataTable.use(DataTableBs5);

import {
    HasError,
    AlertError,
} from 'vform/src/components/bootstrap5';

export default {
    name: "Thanks",
    components: {
        'has-error': HasError,
        'alert-error': AlertError,
        'DataTable': DataTable
    },
    data() {
        return {
            data: [],
            ct_url: '/api/cetak_tabulasi/' + this.$route.query.tipe_survey + '/' + this.$route.query.year,
            ch_url: '/api/cetak_hasil/' + this.$route.query.tipe_survey + '/' + this.$route.query.year,
            factored_recapitulation: [],
            nilai_sikm: 0,
            konversi: 0,
            mutu_pelayanan: '',
            rangkuman_responden: [],
            gender: [],
            age: [],
            education: [],
            work: [],
            dataunit: [],
            calcurl: '/api/calc-recap-year/',
            year: this.$route.query.year,
            tipe_survey: this.$route.query.tipe_survey,
            loading: false,
            disabled: false,
            editModal: false,
            detailToken: 0,
            romawi: { 1: 'I', 2: 'II', 3: 'III', 4: 'IV' },
            detailModal: {
                show: false,
                loading: false,
                error: '',
                id_layanan: null,
                nama: '',
                data: null,
            },
            columns: [
                { data: 'DT_RowIndex', className: "text-center fontsmaller smallfont" },
                { data: 'layanan.name', className: "fontsmaller smallfont" },
                { data: 'index_pelayanan', className: "text-center fontsmaller smallfont" },
                { data: 'konversi', className: "text-center fontsmaller smallfont" },
                { data: 'mutu_pelayanan', className: "text-center fontsmaller smallfont" },
                { data: 'jumlah_responden', className: "text-center fontsmaller smallfont" },
                { data: 'aksi', className: "text-center fontsmaller smallfont" },
            ]
        };
    },
    methods: {
        getProperty: function (name) {
            return this[name];
        },
        logOut() {
            this.$store.dispatch('auth/logout');
            this.$router.push('/login');
        },
        onAksiClick(e) {
            // Tombol "Detail" dibuat dari HTML server (DataTables), jadi ditangani lewat event delegation
            const el = e.target.closest ? e.target.closest('.btn-aksi-detail') : null;
            if (!el) return;
            e.preventDefault();
            this.openDetail(el.dataset.idLayanan, el.dataset.namaLayanan);
        },
        openDetail(idLayanan, nama) {
            const token = ++this.detailToken;
            this.detailModal = {
                show: true,
                loading: true,
                error: '',
                id_layanan: idLayanan,
                nama: nama,
                data: null,
            };
            document.body.style.overflow = 'hidden';
            document.addEventListener('keydown', this.onEscKey);

            axios
                .get('/api/detail-layanan/' + this.tipe_survey + '/' + this.year + '/' + idLayanan)
                .then((response) => {
                    if (token !== this.detailToken) return;
                    this.detailModal.data = response.data;
                    if (response.data.layanan && response.data.layanan.name) {
                        this.detailModal.nama = response.data.layanan.name;
                    }
                })
                .catch(() => {
                    if (token !== this.detailToken) return;
                    this.detailModal.error = 'Gagal memuat detail layanan. Silakan coba lagi.';
                })
                .finally(() => {
                    if (token !== this.detailToken) return;
                    this.detailModal.loading = false;
                });
        },
        closeDetail() {
            this.detailToken++;
            this.detailModal.show = false;
            document.body.style.overflow = '';
            document.removeEventListener('keydown', this.onEscKey);
        },
        onEscKey(e) {
            if (e.key === 'Escape') this.closeDetail();
        },
        loadData() {
            axios
                .get('/api/get/rekapitulasi/' + this.$route.query.tipe_survey + '/' + this.$route.query.year)
                .then((response) => {
                    console.log('response getRekapTahunan');
                    console.log(response.data);
                    this.data = response.data.data;
                    this.factored_recapitulation = response.data.factored_recapitulation;
                    this.nilai_sikm = response.data.nilai_sikm;
                    this.konversi = response.data.konversi;
                    this.mutu_pelayanan = response.data.mutu_pelayanan;
                    this.rangkuman_responden = response.data.rangkuman_responden;
                    this.gender = response.data.rangkuman_responden.gender;
                    this.age = response.data.rangkuman_responden.age;
                    this.education = response.data.rangkuman_responden.education;
                    this.work = response.data.rangkuman_responden.work;
                    this.$Progress.finish();
                });

            axios
                .get('/api/unit-rekap-tahunan/' + this.$route.query.tipe_survey + '/' + this.$route.query.year)
                .then((response) => {

                    console.log('response rekapUnitTriwulan');
                    console.log(response.data);
                    this.dataunit = response.data;
                    this.$Progress.finish();

                });
        }
    },
    mounted() {
        this.loadData();
    },
    created() {
        this.$Progress.start();
    },
    mounted() {
        this.loadData();
        // alert(this.$route.query.year);
    },
    beforeUnmount() {
        document.body.style.overflow = '';
        document.removeEventListener('keydown', this.onEscKey);
    },
    watch: {
        '$route.query.tipe_survey': {
            handler: function (tipe_survey) {
                console.log('tipe_survey');
                console.log(tipe_survey);
                this.tipe_survey = this.$route.query.tipe_survey;
                this.$Progress.start();
                this.loadData();
            },
            deep: true,
            immediate: true
        },
        '$route.query.year': {
            handler: function (year) {
                console.log('year');
                console.log(year);
                this.year = this.$route.query.year;
                this.$Progress.start();
                this.loadData();
            },
            deep: true,
            immediate: true
        }
    }
};
</script>
  
<style scoped>
@import 'datatables.net-dt';
@import 'bootstrap';
@import 'datatables.net-bs5';

.content-wrapper {
    margin-left: 0 !important;
}

.marginpadding-minimal {
    padding: 5px !important;
    margin: 5px !important;
}

.marginpadding-minimal th {
    padding: 5px !important;
    margin: 5px !important;
}

.centered {
    text-align: center;
    vertical-align: middle;
}

.abu-abu-gelap {
    background-color: silver;
}

.abu-abu {
    background-color: whitesmoke;
}

.righted {
    text-align: right;
    vertical-align: middle;
}

.main-footer {
    margin-left: 0 !important;
}

.main-header {
    margin-left: 0 !important;
}

.main-header {
    --bs-navbar-padding-x: 1rem !important;
}

.fontsmaller {
    font-size: x-small !important;
}

.smallfont {
    font-size: x-small !important;
}

/* Tombol kolom Aksi (HTML dari server, jadi pakai :deep) */
:deep(.btn-aksi-layanan) {
    display: inline-block;
    font-size: x-small;
    line-height: 1.4;
    padding: 3px 9px;
    margin: 1px 2px;
    border-radius: 4px;
    color: #fff !important;
    text-decoration: none !important;
    cursor: pointer;
    white-space: nowrap;
}

:deep(.btn-aksi-detail),
.btn-aksi-detail {
    background-color: #007bff;
}

:deep(.btn-aksi-cetak),
.btn-aksi-cetak {
    background-color: #6c757d;
}

.btn-aksi-layanan {
    display: inline-block;
    font-size: small;
    padding: 6px 14px;
    border-radius: 4px;
    color: #fff !important;
    text-decoration: none !important;
}

/* Modal Detail Layanan */
.dl-backdrop {
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.55);
    z-index: 2000;
    display: flex;
    align-items: flex-start;
    justify-content: center;
    padding: 30px 12px;
    overflow-y: auto;
}

.dl-dialog {
    background: #fff;
    width: 100%;
    max-width: 1000px;
    border-radius: 6px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
    display: flex;
    flex-direction: column;
    max-height: calc(100vh - 60px);
}

.dl-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    padding: 14px 18px;
    border-bottom: 1px solid #dee2e6;
}

.dl-title {
    margin: 2px 0;
    font-weight: 600;
}

.dl-sub {
    font-size: small;
    color: #6c757d;
    text-transform: uppercase;
}

.dl-close {
    background: none;
    border: 0;
    font-size: 28px;
    line-height: 1;
    cursor: pointer;
    color: #6c757d;
}

.dl-body {
    padding: 16px 18px;
    overflow-y: auto;
}

.dl-footer {
    padding: 12px 18px;
    border-top: 1px solid #dee2e6;
    display: flex;
    justify-content: flex-end;
    gap: 8px;
}

.dl-btn-close {
    border: 1px solid #adb5bd;
    background: #fff;
    border-radius: 4px;
    padding: 6px 14px;
    font-size: small;
    cursor: pointer;
}

.dl-cards {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin-bottom: 14px;
}

.dl-card {
    flex: 1 1 150px;
    border: 1px solid #dee2e6;
    border-radius: 6px;
    text-align: center;
    padding: 10px 8px;
    background: whitesmoke;
}

.dl-card-label {
    font-size: x-small;
    text-transform: uppercase;
    color: #6c757d;
}

.dl-card-value {
    font-size: 28px;
    font-weight: 700;
}

.dl-card-value-sm {
    font-size: 16px;
    padding: 8px 0;
}

.dl-section {
    margin: 18px 0 8px;
    font-weight: 600;
    text-transform: uppercase;
}

.dl-scroll {
    overflow-x: auto;
}

.dl-table {
    font-size: small;
    background: #fff;
}

.dl-table thead th {
    background: silver;
}

.dl-hasil {
    background: #fff;
    min-width: 760px;
}
</style>