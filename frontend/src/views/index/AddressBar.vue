<script setup>
import { onMounted, ref } from 'vue'
import { useScopedI18n } from '@/i18n/app'
import { useRouter } from 'vue-router'
import { User, ExchangeAlt } from '@vicons/fa'

import { useGlobalState } from '../../store'
import { api } from '../../api'
import Login from '../common/Login.vue'
import TelegramAddress from './TelegramAddress.vue'
import LocalAddress from './LocalAddress.vue'
import AddressManagement from '../user/AddressManagement.vue'
import { getRouterPathWithLang } from '../../utils'
import AddressSelect from '../../components/AddressSelect.vue'
import AddressCredentialModal from '../../components/AddressCredentialModal.vue'

const router = useRouter()

const {
    jwt, settings, showAddressCredential,
    isTelegram, addressPassword, showUserSystem, showUserMailboxes
} = useGlobalState()

const { locale, t } = useScopedI18n('views.index.AddressBar')

const showAddressManage = ref(false)

const onUserLogin = async () => {
    await router.push(getRouterPathWithLang("/user", locale.value))
}

onMounted(async () => {
    await api.getSettings();
});
</script>

<template>
    <div>
        <n-card :bordered="false" embedded v-if="!settings.fetched">
            <n-skeleton style="height: 50vh" />
        </n-card>
        <div v-else-if="settings.address">
            <n-alert type="info" :show-icon="false" :bordered="false">
                <AddressSelect>
                    <template #actions>
                        <n-button class="address-manage" size="small" tertiary type="primary"
                            @click="showAddressManage = true">
                            <n-icon :component="ExchangeAlt" />
                            {{ t('addressManage') }}
                        </n-button>
                    </template>
                </AddressSelect>
            </n-alert>
        </div>
        <div v-else-if="isTelegram">
            <TelegramAddress />
        </div>
        <div v-else-if="showUserMailboxes" class="center">
            <n-card :bordered="false" embedded style="max-width: 900px; width: 100%;">
                <AddressManagement />
            </n-card>
        </div>
        <div v-else class="center-col">
            <n-card :bordered="false" embedded style="max-width: 600px;">
                <n-alert v-if="jwt" type="warning" :show-icon="false" :bordered="false" closable>
                    <span>{{ t('fetchAddressError') }}</span>
                </n-alert>
                <Login />
                <n-divider v-if="showUserSystem" />
                <n-button v-if="showUserSystem" @click="onUserLogin" type="primary" block secondary strong>
                    <template #icon>
                        <n-icon :component="User" />
                    </template>
                    {{ t('userCenter') }}
                </n-button>
            </n-card>
            <n-card :bordered="false" embedded style="max-width: 600px; margin-top: 16px; text-align: left;">
                <h3 style="margin: 0 0 8px;">Cara Penggunaan — Temp Email redy.web.id</h3>
                <p style="margin: 0 0 6px;"><strong>1. Bikin alamat baru (hanya admin)</strong></p>
                <ul style="margin: 0 0 10px; padding-left: 20px;">
                    <li>Buka panel Admin (<span style="font-family: monospace;">/admin</span>) dan login pakai password admin.</li>
                    <li>Mailbox Management → Create Email Address.</li>
                    <li>Acak: klik "Generate Fake Name". Kalau switch prefix nyala, "tmp" nempel di depan nama.</li>
                    <li>Nama khusus: matiin switch prefix, ketik nama sendiri, klik Create.</li>
                    <li>Alamat jadi <span style="font-family: monospace;">nama@redy.web.id</span>. Simpan credential (JWT) / link auto-login dari dialog sukses.</li>
                </ul>
                <p style="margin: 0 0 6px;"><strong>2. Buka mailbox</strong></p>
                <ul style="margin: 0 0 10px; padding-left: 20px;">
                    <li>Di halaman utama, masukin Email Address Credential (JWT) lalu klik "Log In to Mailbox".</li>
                    <li>Atau klik link auto-login dari dialog sukses saat bikin alamat.</li>
                </ul>
                <p style="margin: 0 0 6px;"><strong>3. Lihat semua mail masuk</strong></p>
                <ul style="margin: 0 0 10px; padding-left: 20px;">
                    <li>Panel Admin → Emails (semua mail ke domain ini tercatat di sana).</li>
                </ul>
                <p style="margin: 0 0 6px;"><strong>Catatan</strong></p>
                <ul style="margin: 0; padding-left: 20px;">
                    <li>Pengunjung tidak bisa bikin alamat sendiri (registrasi ditutup) — hanya admin yang bisa.</li>
                    <li>Mail ke alamat yang belum dibuat di UI tetap tersimpan dan terlihat di Admin → Emails, tapi untuk dibaca lewat mailbox, alamatnya harus dibuat dulu.</li>
                    <li>Pengaturan routing email (catch-all dll.) ada di Cloudflare Dashboard → Email Routing, bukan di sini.</li>
                    <li>Masuk admin: ketuk logo di pojok kiri atas 5 kali, atau buka <span style="font-family: monospace;">/admin</span> langsung, lalu masukin password admin. Di aplikasi Android juga sama — ketuk logo 5 kali (tidak ada address bar).</li>
                </ul>
            </n-card>
        </div>
        <AddressCredentialModal v-model:show="showAddressCredential" :address="settings.address" :jwt="jwt"
            :address-password="addressPassword" />
        <n-modal v-model:show="showAddressManage" preset="card" :title="t('addressManage')"
            style="width: 720px;">
            <TelegramAddress v-if="isTelegram" />
            <AddressManagement v-else-if="showUserMailboxes" />
            <LocalAddress v-else />
        </n-modal>
    </div>
</template>

<style scoped>
.n-alert {
    margin-top: 10px;
    margin-bottom: 10px;
    text-align: center;
}

.n-card {
    margin-top: 10px;
}

.center {
    display: flex;
    text-align: left;
    place-items: center;
    justify-content: center;
    margin: 20px;
}

.center-col {
    display: flex;
    flex-direction: column;
    align-items: center;
    margin: 20px;
}

.address-manage {
    flex: 0 0 auto;
    white-space: nowrap;
}

</style>
